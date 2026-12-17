# Viewable Solar System 

I built a 3D solar system in WebGL2. All eight planets orbit the Sun. The sizes, distances, and speeds are stylized so thesystem is easy to see.

## Controls

Scroll wheel can zoom in and out of the planets. Scroll up on the canvas to zoom in and scroll down to zoom out.

## How it works
The sun and planets share a sphere mesh. Model matrices scale and position each body, and a perspective camera shows the scene. Depth testing handles overlapping objects, and lighting illuminates the side of each planets that faces the sun. The animation uses delta time to keep orbital motion consistent.



## What would I add?

I would add orbit paths. The planets just move in a different pattern than one another, so I would work on that more. I would also add planet textures for realism. I couldn't figure out how to add saturn's rings so that is another one. I would also add the ability to click and drag the solar system to inspect planets closer. 