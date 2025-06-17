# Known Issues
### Issue: Filename has appended "_modified", but when uploaded to Radiaverse, the track shows the original title
**Future Fix.** Radiaverse currently takes the track name from the file's JSON "title" data, not the filename. I might fix the code to also modify the title field, but this is pretty easy to do in a plaintext editor like BBEdit.
### Issue: With really long tracks, it's hard to accurately select the area I want to excise.
**Future Fix.** The width of the slider is based on the full start and end time of a track, so if you make long tracks over multiple days, you will have a hard time making clean selections. This may be fixed down the road, but we'd need to rewrite a good portion of the noUISlider code for it to work.
### Selecting a file, uploading, then using the file selector and closing without selecting a file removes time sliders, but leaves map data.
**Might Fix.** Don't do this and you won't run into this issue.
### Start time, end time, and distance in .rctrk file remain unchanged after points are excised.
**No Fix Planned.** Radiaverse does use distance and time period data, but most excised data will be a small portion of the total track.
### Downloading excised file on iOS gives .json instead of .rctrk extension for the modified file.
**Looking into this.**

