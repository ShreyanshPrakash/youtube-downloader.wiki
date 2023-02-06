
### Search Section :

- User can paste a YouTube video in the search input box
- If the url is valid, the download button will be enabled
- On click of download button, an entry is created in the download queue
- This entry, will fetch the video info for the url passed
- Meanwhile, a spinner will be shown to let user know it's in progress


### Video Card :

- Each video card will have a controller component which will fetch the video details and pass to the Video card
- Basically, the Video Card will be a dumb component


### Playlist | Channel :

- In the first call, get the overall info of the playlist/ channel to show to the user. This can include total videos and maybe title and thumbnail of each video (--dump-single-json --flat-playlist)
- Next make the call to get per video info one by one (--dump-json)





