# class HTTPConnectionModel 

creates base connection to server

# class ApiConnectionObject

inheritance from HTTPConnectionModel

parses json data from response

# class DataModel

contains ApiConnectionObject

loads and keeps data from server

#class VideoItem 

base class for server

# class PlayerView

displays video from url

# class ImageDownloadModel

dowloads and cashes images 

# class VideoCell

displays VideoItem

# class ViewController 

main controller

contains PlayerView, UITableView, DataModel

loads data, displays it in views
