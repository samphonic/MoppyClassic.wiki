###How do I control the volume on these things?
There's no way to directly control the volume of the floppy drives, but there are some techniques you can use to fake it:
* Putting a floppy disk in the drive makes it a tiny bit softer.
* Using multiple drives to double the same part in a song will make it easier to hear it over other parts.
* Some floppy drives are just louder than others; you can rearrange the MIDI file to assign parts accordingly.

###Will this run on (RasPi,Android,&c.)?
The sort answer is: maybe.  The actual interface with the floppy drives needs sub-millisecond timing to get all the pitches correct, so you'll need hardware capable of that connected to the drives.  As far as the Java application goes though, that should run fairly well on most Java-capable platforms.  Several people have already begun work on various ports, such as:  
*Insert list of ports as they are found*