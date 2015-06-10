# Entity dependencies
By default, the importcut app rely on 'CustomEntity09' and 'Cut' entities to be enabled in your Shotgun site in order to run.

When importing an EDL (Cuts), a CustomEntity09 will be created for each 'LOC' entry found in the EDL. The EDL's "Source time-code in" and "Source time-code out" will be mapped to the "Timecode Cut In" and "Timecode Cut Out" properties, and the EDL's "Edit time-code in" and "Edit time-code out" values will be mapped to the "Timecode EDL In" and "Timecode EDL Out" properties of the custom entity.