This is my processing sketchbook repository site.

Latest sketchbook code that I've added is a Mondrian Like Subdivision algorithm.  It is a recursive algorithm that can be controlled through the 'Level' variable while changing the 'boundary' controls the degree of randomness going from 0 (total randomness) to .5 (least random).  

Some added things to keep in mind for the coding:

It includes both animated drawing and animated but fixed drawings which seemed initially a challenge but the key 
to this that I've found:  

1) It seems you could render() a frame and recall this for any still frame animated data that need be re rendered on the draw() loop, or 
2) Do what I did which is use the last animated frame data which leads into still frame data, recording and storing this data and re rendering it on each draw pass...this could be cumbersome as data builds, however, 
so 1) could be a better approach for large scale data complexity.  Keep in mind, if you use approach 2) then you 
not only need to re render as in using all necessary parametric state data but have all object rendering paths saved.  Thus if you are also using a given array of distinct objects (e.g., not only lines but circles, ellipses or other types of polygons) then you'd need to likely have these stored in some dictionary or map form for referencing alongside.  Thus in the end point 1) might prove far easier in many circumstances if you aren't actually animating a given geometric collection of objects as I have reasoned.

Still approach 2) works even so pretty well as I've seen.        
