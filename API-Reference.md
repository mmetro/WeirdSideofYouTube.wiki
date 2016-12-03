# General API
## /api/getrandomvideo
Gets a random video as a JSON object
## /api/getvidrange/x/y
Gets a range of videos in the databse, ranging from x to y (/api/getvidrange/1/50)
Can only get 50 videos in one request
## /gethistory
Gets the video viewing history for the user as a JSOn object.  Must be logged in.

# Admin API
## /admin/getvidrange/x/y
Similar to /api/getvidrange/x/y, but this request returns all of the information about a video
## /admin/crawlreddit
Starts a crawl of reddit to add more videos to the database