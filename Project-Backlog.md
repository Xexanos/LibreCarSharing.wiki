## A Backlog for all features that might or might not get into the project

* CarWizard (Let the App find the most suitable Car for your needs)
 * When, How long, Where, How far, How many seats
* Save pictures localy

` <!--
            Resteasy Provider
        -->
        <dependency>
            <groupId>org.jboss.resteasy</groupId>
            <artifactId>resteasy-multipart-provider</artifactId>
            <scope>provided</scope>
        </dependency>


[16:26] 
<dependency>
            <groupId>commons-io</groupId>
            <artifactId>commons-io</artifactId>
            <version>2.4</version></dependency>



@Stateless
@Path("/upload")
public class UploadResource {

   @Inject
    private Uploads uploads;

   @POST
    @Path("/image")
    @Consumes(MediaType.MULTIPART_FORM_DATA)
    @Produces(MediaType.APPLICATION_JSON)
    public Response uploadImages(MultipartInput input) throws IOException {
        //Get file data to save
        final List<InputPart> inputParts = input.getParts();

       String image = null;

       for (InputPart inputPart : inputParts) {
            try {
                if ("image".equals(inputPart.getMediaType().getType())) {
                    //Use this header for extra processing if required
                    final MultivaluedMap<String, String> header = inputPart.getHeaders();

                   // convert the uploaded file to inputstream
                    final InputStream inputStream = inputPart.getBody(InputStream.class, null);
                    final byte[] imageBytes = IOUtils.toByteArray(inputStream);

                   image = uploads.saveImage(imageBytes, getFileName(header));
                } else {
                    return Response.status(Response.Status.PRECONDITION_FAILED).build();
                }
            } catch (Exception e) {
                return Response.status(Response.Status.PRECONDITION_FAILED).build();
            }
        }
        final JsonObject object = Json.createObjectBuilder()
                .add("image", image)
                .build();
        return Response.status(Response.Status.CREATED).entity(object).build();
    }

   private String getFileName(MultivaluedMap<String, String> header) {
        String[] contentDisposition = header.getFirst("Content-Disposition").split(";");

       for (String filename : contentDisposition) {
            if ((filename.trim().startsWith("filename"))) {

               String[] name = filename.split("=");

               String finalFileName = name[1].trim().replaceAll("\"", "");
                return finalFileName;
            }
        }
        return "unknown";
    }
}


[16:28] 
@Stateless
public class Uploads {

   @Inject
    private Logger logger;

   @Inject
    private EntityManager em;

   @Resource(mappedName = "java:global/imagefilepath")
    private String UPLOADED_FILE_PATH;

   public String saveImage(byte[] data, String filename) {
        final String name = save(data, filename, "images/");

       return "images/" + name;
    }

   private String save(final byte[] data, String filename, final String subpath) {
        final String filepath = UPLOADED_FILE_PATH;

       filename = replaceUmlaute(filename);

       final Path dir = Paths.get(filepath + subpath);

       logger.info(filepath + subpath + filename);

       try {
            if (Files.notExists(dir)) {
                Files.createDirectory(dir);
            }

           return this.saveNewFile(filename, data, dir, 0);
        } catch (IOException ex) {
            logger.log(Level.SEVERE, ex.getMessage());
            return null;
        }
    }

   private String saveNewFile(String filename, final byte[] data, final Path dir, int counter) {
        Path newFile = dir.resolve(filename);

       if(counter > 0) {
            filename = filename.substring(2);
        }

       try {
            if (Files.notExists(newFile)) {
                Files.write(newFile, data);
            } else {
                saveNewFile(counter + "_" + filename, data, dir, counter+1);
            }
        } catch (IOException ex) {
            logger.log(Level.SEVERE, ex.getMessage());
            return null;
        }

       return newFile.getFileName().toString();
    }

   private static String[][] UMLAUT_REPLACEMENTS = { { new String("Ä"), "Ae" }, { new String("Ü"), "Ue" }, { new String("Ö"), "Oe" }, { new String("ä"), "ae" }, { new String("ü"), "ue" }, { new String("ö"), "oe" }, { new String("ß"), "ss" }, { new String(" "), "_" } };
    public static String replaceUmlaute(String orig) {
        String result = orig;

       for (int i = 0; i < UMLAUT_REPLACEMENTS.length; i++) {
            result = result.replace(UMLAUT_REPLACEMENTS[i][0], UMLAUT_REPLACEMENTS[i][1]);
        }

       return result;
    }
}`