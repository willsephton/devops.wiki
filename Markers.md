[Home](https://github.com/willsephton/devops/wiki) - Map Marker functionality created and implemented by Kyle Roberts, documentation first added on 27/11/2023 by Kyle Roberts

Authors:
* Kyle Roberts

# What is a Marker
A marker identifies a location on the map. 

A marker within our application uses a custom image to display the location on the map which, a user has inputted by using the Add Marker functionality displayed below. It can also be referred to as an "icon" or "Point of Interest"

# User Guide 
### Open map upon start up
To open the map upon start up, a user would need to navigate to the homepage of the Insert Team Name Here Application, you then click the dropdown 'Map' button in the NavBar, which will give two options 'Open map' and 'Add/Edit Markers', click the 'Open Map' option and the initial page as of 28/11/2023 will be shown:

![NavBar Map Dropdown](https://github.com/willsephton/devops/assets/115091926/4739b9f6-e8e6-46ac-9da6-ad0808abdeaa)

![Open Map Page](https://github.com/willsephton/devops/assets/115091926/84d6bd75-4383-46a0-8c4c-f350742750f7)

As you can see, there is currently 1 marker point sat on the map, which is currently hard coded in (28/11/2023). To view and edit this point, please see below.

### How to Add Markers
To add a marker, a user would need to navigate to the homepage of the Insert Team Name Here Application, you then click the dropdown 'Map' button in the NavBar, which will give two options 'Open map' and 'Add/Edit Markers', click the 'Add/Edit Marker' option and the initial page will be shown:

![Add Edit Page Upon StartUp](https://github.com/willsephton/devops/assets/115091926/5b8e9a31-a344-447c-97cd-6657a60726d5)

As shown above, this is the initial Points List that is currently shown upon start up (28/11/2023) with the one marker point on the list, shown in the screenshot above. As you can see there are three options on the page; 'Add Point', 'Modify Point' and 'Delete Point'. For the section of this tutorial we will be focusing on the 'Add Point' button, circled below:

![Add Edit Page Upon StartUp Copy](https://github.com/willsephton/devops/assets/115091926/ab21f63e-9074-4e39-804f-5a18f215b625)

Clicking this button will take you to the view modify page, where it will allow you to add a new point to the application for a user to view. This form can be seen below:

![Add map Point Map](https://github.com/willsephton/devops/assets/115091926/4eca2c44-739c-4a3d-9cd2-a15e56074c98)

As you can see above, there are 5 editable fields for a user to input the required information, these are; Name, Description, Category, Latitude and Longitude. The ID field, is not editable as it needs to auto-increment for every marker added to the application. Once the user has inputted the required information. Click the Modify/Create Button to add the point to list and to the map. Below is new map points added to the points list:

![Add Edit Page Added Markers](https://github.com/willsephton/devops/assets/115091926/e3de47d8-0b16-4d25-8746-f9816c06021c)


A user should note that the coordinates need to be inputted as Decimal Degrees (DD). So the Capital for Oslo with coordinates: 59.9139° N, 10.7522° E would need to be inputted as 59.9139 and 10.7522, respectively. Whereas Rio De Janeiro with coordinates: 22.9068° S, 43.1729° W would need to be inputted as -22.9068 and -43.1729, respectively. 

The for this is a positive latitude in DD would have the North symbol N, where as a negative latitude would have the South symbol S. 
Positive longitude in DD would have the East symbol E, where as the negative longitude would have the West symbol W.

To convert from Degree, Minute, Seconds is also quite easy. Consider the latitude value 39° 25' 30". This value needs to be converted to use it in Strater. There are 60 minutes in one degree and 3600 seconds in one degree. To convert minutes and seconds to DD, divide minutes by 60, divide seconds by 3600, and then add the results to obtain the decimal equivalent. Use the following formula to make the conversion:

DD = Degrees + (Minutes/60) + (Seconds/3600)

For Example, to convert 39° 25' 30" to decimal degrees

1. First, convert minutes and seconds to their degree equivalents and add the results
    25'/60 = 0.4167°
    30"/3600 = .0083°
    and 0.4167° + 0.0083° = 0.425°

2. Then, add this number to the number of degrees.
    39° + 0.425° = 39.425°

3. So, the final result is:
    39° 25' 30" = 39.425°


### How to Modify Markers

To modify a point, it follows a rather similar process to adding a point, however, you click the 'Modify Point' button to the right of the point in a list. 

![Add Edit Page Added Markers cpoy](https://github.com/willsephton/devops/assets/115091926/6b4bf6a8-f8bc-4aa6-86e9-13feebe326e8)

This will then take you to the same page as the Add Point button, with the only difference being that the inputs are auto-filled ready to be edited.

![Modify Point Edit Page](https://github.com/willsephton/devops/assets/115091926/0b9accee-34e3-4cdb-9de6-ef1bf785e745)

Once you have updated the information you want to update, press the 'Modify/Create Button' at the bottom of the input fields. In the example below, I have changed the longitude for both Goodison Park and Titanic Belfast as I forgot to add the `-` sign to them and slightly changed the description of Fratton Park 

![Point List Modified, last 2 points had incorrect cooridnates](https://github.com/willsephton/devops/assets/115091926/8f4403b8-d204-42e7-a2aa-40c2f54eceb3)

### How to Delete Markers

Deleting a marker is simple, all that is required is for a user too to click the 'Delete Point' button on the right of the point they wish to delete.

![Point List Modified, last 2 points had incorrect cooridnates copy](https://github.com/willsephton/devops/assets/115091926/749060d4-c2b8-4fb2-8768-d4c2e873bb7f)

As you can see below, I opted to delete Goodison Park from my points list, this change is then reflected in the points list:

![Points list 1 deleted](https://github.com/willsephton/devops/assets/115091926/e7ffbb24-f771-472d-b7b7-a46250ffc70a)

### View Added Markers on Map

Finally, to view your markers you have added and inputted on the map, click the 'Open Map' button on the 'Map' button in the NavBar, this will then take you to the Map page, but this time it will have the points you have added to the points list:

![Map with points](https://github.com/willsephton/devops/assets/115091926/a6aa954d-b208-4880-826f-98e8e90c4106)

This map has been expanded out using the zoom controls in the top left of the map page, alternatively you could use the scroller on a mouse to do so.

Finally, if you click the Map Point on the map, a pop will be displayed, giving you the details of everything you have just added to the points list:

![Marker description when clicked on](https://github.com/willsephton/devops/assets/115091926/8924ed28-5ed9-4f12-88b7-69b3fd64b34f)

# Developers Guide
### Code that allows the Marker functionality to work
Below is the folder structure and the files highlighted, that are pertinent to the map marker functionality.

![Folder structure](https://github.com/willsephton/devops/assets/115091926/613728e4-cf78-4028-94e2-1fed96132ba8)

First we will start at the bottom of the structure on the MapPoint.java page. As you can see this is stored in folder structure org.solent.spring.map.model. Below is the java code (as of 30/11/2023) stored in the MapPoint class:

    @Entity
    public class MapPoint {
        @Id
        @GeneratedValue
        private Long id;
        private String name;
        private String description;
        private String category;
        private double lat;
        private double lng;
        private String photoUrl;


        @SuppressWarnings("unused")
        public MapPoint()
        {
        }

        public MapPoint(String name, String description, String category, double lat, double lng){
            this.name = name;
            this.description = description;
            this.category = category;
            this.lat = lat;
            this.lng = lng;
        }

        public Long getId() {
            return id;
        }

        public void setId(Long id) {
            this.id = id;
        }

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }

        public String getCategory(){
            return category;
        }

        public void setCategory(String category){
            this.category = category;
        }

        public String getDescription() {
            return description;
        }

        public void setDescription(String description) {
            this.description = description;
        }

        public double getLat() {
            return lat;
        }

        public void setLat(double lat) {
            this.lat = lat;
        }

        public double getLng() {
            return lng;
        }

        public void setLng(double lng) {
            this.lng = lng;
        }

        public String getPhotoUrl() {
            return photoUrl;
	}

	public void setPhotoUrl(String photoUrl) {
	    this.photoUrl = photoUrl;
	}

        @Override
        public String toString() {
            return "Map point: {" +
                "id=" + id +
                ", name='" + name + '\'' +
                ", description='" + description + '\'' +
                ", category='" + category + '\'' +
                ", lat=" + lat +
                ", lng=" + lng +
                ", photo=" + photoUrl +
                '}';
        }
    }

Above is a class that is the applications dynamic data structure, that is independent of the UI and directly manages the data, logic and rules of the application. It stores all the information that is pertinent to a Map Marker and includes; The ID, the Name, the Description, the Category, the Latitude, the Longitude and the photo URL.

As you can see, it is full of getter and setter methods that allows a developer to call these public methods, to retrieve information for adding, modifying, deleting and selecting a marker.

Next is the PageController java page stored in the folder structure org.solent.spring.map.controller which stores the mapping requests for a JSP page, in this case it will be the poitnList, viewModifyPoint and map JSP pages. The code (as of 30/11/2023) can be seen below:

    @Controller
    public class PageController {
    final static Logger LOG = LogManager.getLogger(PageController.class);
    
    @Autowired
    MapPointRepository mapPointRepository;
    
    @Autowired
    FileUploadDAO fileUploadDao;
    
    @RequestMapping("/pointList")
	public String photoPage(Model model) {
		LOG.debug("/pointList called");

		List<MapPoint> mapPoints = mapPointRepository.findAll();

		model.addAttribute("mapPoints", mapPoints);

		return "PointListJsp";
	}

	@RequestMapping(value = "/viewModifyPoint", method = { RequestMethod.POST })
	@Transactional
	public String photoModify(@RequestParam(value = "action", required = false) String action,
			@RequestParam(value = "pointId", required = false) String pointId,
			@RequestParam(value = "pointName", required = false) String pointName,
			@RequestParam(value = "pointDescription", required = false) String pointDescription,
			@RequestParam(value = "pointCategory", required = false) String pointCategory,
			@RequestParam(value = "pointlat", required = false) String pointlat,
			@RequestParam(value = "pointlon", required = false) String pointlon,
			@RequestParam(value = "pointphotoUrl", required = false) String pointphotoUrl,
			// used to upload the image file
			@RequestParam(value = "image", required = false) MultipartFile multipartFile,

			Model model) {
		LOG.debug("/viewModifyPoint called: " + " action=" + action + " pointId=" + pointId + " pointName=" + pointName
				+ " pointDescription=" + pointDescription + " pointCategory=" + pointCategory + " pointlat=" + pointlat
				+ " pointlon=" + pointlon + " pointphotoUrl=" + pointphotoUrl);
		String message = "";
		String errorMessage = "";

		MapPoint mapPoint = new MapPoint();

		if ("deletePoint".equals(action)) {
			try {
				Long id = Long.valueOf(pointId);
				Optional<MapPoint> mapPointOption = mapPointRepository.findById(id);
				if (mapPointOption.isPresent()) {
					mapPoint = mapPointOption.get();
					String oldFileName = mapPoint.getPhotoUrl();
					String relativeUploadDir = "/user-photos/" + mapPoint.getId();
					if (oldFileName != null && !oldFileName.isEmpty())
						fileUploadDao.deleteIfExistsFile(relativeUploadDir, oldFileName);
					mapPointRepository.deleteById(id);
				}
				model.addAttribute("message", "deleted point id=" + pointId);
				LOG.debug("deleted point id=" + pointId);
			} catch (IOException e) {
				LOG.debug("problem deleting file locally ", e);
				errorMessage = "problem saving file locally " + e.getMessage();
			}

			return "redirect:/pointList";

		} else if ("newPoint".equals(action)) {
			LOG.debug("newPoint action called ");
			// do nothing - just return a page to update the point

		} else if ("modifyPoint".equals(action)) {
			if (pointId == null || pointId.isEmpty()) {
				LOG.debug("modifyPoint action called - no id so new point ");
				// new point - create in database
			} else {
				LOG.debug("modifyPoint called point id=" + pointId);
				Long id = Long.valueOf(pointId);
				Optional<MapPoint> mapPointOption = mapPointRepository.findById(id);
				if (mapPointOption.isPresent()) {
					mapPoint = mapPointOption.get();
				} else {
					LOG.error("errorMessage", "cannot find point id=" + pointId + " to update ");
					model.addAttribute("errorMessage", "cannot find point id=" + pointId + " to update ");
					return "redirect:/pointList";
				}
			}

		} else if ("updatePoint".equals(action)) {
			if (pointId == null || pointId.isEmpty()) {
				LOG.debug("updatePoint action called - no id so new point ");
				// new point - create in database
			} else {
				LOG.debug("updatePoint called point id=" + pointId);
				Long id = Long.valueOf(pointId);
				Optional<MapPoint> mapPointOption = mapPointRepository.findById(id);
				if (mapPointOption.isPresent()) {
					mapPoint = mapPointOption.get();
				} else {
					LOG.error("errorMessage cannot find point id=" + pointId + " to update ");
					model.addAttribute("errorMessage", "cannot find point id=" + pointId + " to update ");
					return "redirect:/pointList";
				}
			}
			mapPoint.setName(pointName);
			mapPoint.setDescription(pointDescription);
			mapPoint.setCategory(pointCategory);
			mapPoint.setPhotoUrl(pointphotoUrl);

			try {
				double lat = Double.parseDouble(pointlat);
				double lon = Double.parseDouble(pointlon);
				mapPoint.setLat(lat);
				mapPoint.setLng(lon);
			} catch (Exception e) {
				LOG.error("cannot parse latitude or longitude", e);
				errorMessage = "cannot parse latitude or longitude";
				model.addAttribute("errorMessage", errorMessage);
				model.addAttribute("mapPoint", mapPoint);
				return "ViewModifyPointJsp";
			}

			// save or update
			mapPoint = mapPointRepository.save(mapPoint);
			return "redirect:/pointList";

		} else if ("updatePointPhoto".equals(action)) {
			if (pointId == null || pointId.isEmpty()) {
				LOG.debug("updatePoint action called - no id so new point ");
				// new point - create in database
			} else {
				LOG.debug("updatePoint called point id=" + pointId);
				Long id = Long.valueOf(pointId);
				Optional<MapPoint> mapPointOption = mapPointRepository.findById(id);
				if (mapPointOption.isPresent()) {
					mapPoint = mapPointOption.get();
				} else {
					LOG.error("errorMessage cannot find point id=" + pointId + " to update ");
					model.addAttribute("errorMessage", "cannot find point id=" + pointId + " to update ");
					return "redirect:/pointList";
				}
			}

			// add photo to point
			String oldFileName = mapPoint.getPhotoUrl();
			String fileName = StringUtils.cleanPath(multipartFile.getOriginalFilename());
			mapPoint.setPhotoUrl(fileName);

			mapPoint = mapPointRepository.save(mapPoint);

			String relativeUploadDir = "/user-photos/" + mapPoint.getId();

			try {
				if (oldFileName != null && !oldFileName.isEmpty())
					fileUploadDao.deleteIfExistsFile(relativeUploadDir, oldFileName);
				if (fileName != null && !fileName.isEmpty())
					fileUploadDao.saveFile(relativeUploadDir, fileName, multipartFile);
			} catch (IOException e) {
				LOG.debug("problem saving file locally ", e);
				message = "problem saving file locally " + e.getMessage();
			}

		} else {
			errorMessage = "unknown action called: " + action;
			return "redirect:/pointList";
		}

		model.addAttribute("mapPoint", mapPoint);
		model.addAttribute("message", message);
		model.addAttribute("errorMessage", errorMessage);

		return "ViewModifyPointJsp";
	}

        @RequestMapping("/map")
        public String mapPage(){
            return "map";
        }
    }

A controller is responsible for controlling the way that a user interacts with an MVC application, in this case getting the page information for a user so that when they call the specific page, it loads for them. Not only this but as seen above, it gets the information that will be shown in the view and is able to save information to the mapPointRepository when a user wants to modify a marker such as adding, editing and deleting. 

After this is the MapApplication java page stored in the same file directory as the code above and this is responsible for initialising the application upon start up, this code (as of 30/11/2023) can be seen below:

![MapApplication java page](https://github.com/willsephton/devops/assets/115091926/6137b3c7-49a8-431b-8912-5a6abd7374ec)

As you can see above, this holds two methods, one to initialise the application seen in the 'main' method, and a 'runner' that upon start up, saves a map marker that is shown on the application, which is currently set at the Southampton Solent University.

Next is looking at the JSP pages 'map', 'pointListJSP' and 'viewModifyPointJSP'. The first one we will look at is the 'map' page, this stores the map a user can interact with and look at their markers, they have saved to the application, with all the code in the pages updated as of 30/11/2023. 

![Map JSP page](https://github.com/willsephton/devops/assets/115091926/7456eaad-46db-444e-a992-63c852201149)

As you can see, this is a very simple JSP page and the map and markers is stored in the `<section>` tags and calls id attributes from two JavaScript pages stored in the file directory src.main.resource.static.js.map.

The Map JavaScript (JS) page can be seen below:

![Map JavaScript page](https://github.com/willsephton/devops/assets/115091926/c7442a7b-a41a-416f-ac7b-09b423876436)

The Marker JS page can be seen below:

![Marker JavaScript page](https://github.com/willsephton/devops/assets/115091926/0ec9ebd5-e92f-4aee-8f7c-cee472adcffd)

The Map JS page calls 3 object methods; L.map, L.tileLayer and controlLoader. The L.map stores the map the user can interact with and holds the center value when the map loads, the minimum zoom and the maximum zoom of the map when the user interacts to view their points. 

After this is L.tileLayer which is essentially a sheet that stores the map markers on the map itself. 

Finally for the Map.js page, is the controlLoader that inputs the markers onto the map.

For the marker.js page has a few more object methods but essentially renders the markers to be used on the map and uses a load of variables in a JSON format to load information such as the size of the marker, the location, name and anything pertinent to the loading the markers on the map.

Next is the PointListJSP jsp page, which allows a user to user to view all the points on the page so that they can edit, delete and add a point. The code for this can be seen below:

![PointListJSP page](https://github.com/willsephton/devops/assets/115091926/bf708c8f-3caf-4e3a-9a9e-595b83b2fb9a)

As shown above, this basically pulls all the markers calling the MapPoint class and shows the user all the points in a list, with all the information relevant to a specific marker. It then takes the ID for each point and allows a user to click a button to either delete the marker, or takes them to the viewModifyPointJSP page that either loads a blank form or all the information needed to the user can change values of the point. 


    <form action="./viewModifyPoint" method="POST">
				<table class="table">
					<thead>
						<tr>
							<th><fmt:message key="label.attribute" /></th>
							<th><fmt:message key="label.value" /></th>
						</tr>
					</thead>
					<tbody>
						<tr>
							<td><fmt:message key="label.id" /></td>
							<td>${mapPoint.id}</td>
						</tr>
						<tr>
							<td><fmt:message key="label.name" /></td>
							<td><input type="text" name="pointName"
								value="${mapPoint.name}" /></td>
						</tr>
						<tr>
							<td><fmt:message key="label.description" /></td>
							<td><input type="text" name="pointDescription"
								value="${mapPoint.description}" /></td>
						</tr>
						<tr>
							<td><fmt:message key="label.category" /></td>
							<td><input type="text" name="pointCategory"
								value="${mapPoint.category}" /></td>
						</tr>
						<tr>
							<td><fmt:message key="label.latitude" /></td>
							<td><input type="text" name="pointlat"
								value="${mapPoint.lat}" /></td>
						</tr>
						<tr>
							<td><fmt:message key="label.longitude" /></td>
							<td><input type="text" name="pointlon"
								value="${mapPoint.lng}" /></td>
						</tr>
						<tr>
							<td><fmt:message key="label.photoURL" /></td>
							<td>${mapPoint.photoUrl}</td>
						</tr>
					</tbody>
				</table>
				<input type="hidden" name="pointId" value="${mapPoint.id}" />
				<input type="hidden" name="pointphotoUrl" value="${mapPoint.photoUrl}" />
				<input type="hidden" name="action" value="updatePoint">
				<button class="btn" type="submit"><fmt:message key="label.modifyCreateBtn" /></button>
			</form>

        <!-- adding photo -->
        <!-- see https://www.codejava.net/frameworks/spring-boot/spring-boot-file-upload-tutorial -->
        <div>
           <label><fmt:message key="label.photo" /> </label>
           <img src="./user-photos/${mapPoint.id}/${mapPoint.photoUrl}" alt="${mapPoint.name} ${mapPoint.id} image" width="100" height="100" />
           
           
           <form action="./viewModifyPoint" method="POST" enctype="multipart/form-data">
               <input class="btn" type="file" name="image" accept="image/png, image/jpeg" capture="camera">
               <input type="hidden" name="pointId" value="${mapPoint.id}" />
                <input type="hidden" name="action" value="updatePointPhoto">
               <button class="btn" type="submit" ><fmt:message key="label.updatePhoto" /></button>
           </form>

Above is two forms on for adding or modifying a marker and one for inserting a photo into the application. All call the mapPoint information which is accessed from clicking the Add Point of Modify Point buttons on the pointsList.

### Class Diagram

![Class Diagram](https://github.com/willsephton/devops/assets/115091926/35f334c2-73d5-432d-a279-af9f4d02cfe3)

As you can see above, this is the class diagram for the how markers are added, edited and displayed within the application. 

This starts in the MapPoint page, this class is used to pass the relevant information around the application from inserting and retrieving values from the database to displaying said information on the relevant webpages. 

As you can see, the MapPoint class and its valued pass through the interface MapPointRespository and passed into the PageController. This is done by calling the required information from the MapPoint class and passing it into the database which the photoModify page does within its function. 

This information is then passed into the mapPage and then displays each point on the map webpage. The MapApplication class initializes the application and calls the MapPointRepository and currently creates a hard coded marker that is displayed and able to be edited on the application when its run. 

Furthermore, due to the fileUploadDao class called in the PageController, this enables a user to upload a photo of the marker onto the application that signifies how the landmark looks.

# Updates to Page

1. Kyle Roberts created the page and added the basic structure of the page up to the 'How to Modify Markers' section on the 27/11/2023
2. Kyle Roberts completed the user guide section on the 28/11/2023
3. Kyle Roberts added further information on the code that allows the map and map marker to function on the 30/11/2023
4. Kyle Roberts added to the class diagram section on the 10/12/2023