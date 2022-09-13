# Spacing Stroke Points
One of the main issues that became immediately visible when first designing this system was the appearance of each stroke was directly tied to the frame rate of the engine and the speed of the cursor. The solution was to track the distance traveled since the last point and only draw a new one past a given threshold. This feature is called "Spacing" in the drawing settings and can be tuned to the desired distance or turned off completely.

![spacing picture](https://user-images.githubusercontent.com/57042424/189247668-d73af66e-e42b-4ef4-8747-a6aedeb1b38b.png)

This solution was not perfect, however, as when the cursor traveled further than the threshold distance in one frame, it would essentially skip any point that would have been drawn. The solution was to store new points in a queue and add multiple points to the queue if the distance traveled was too great. While not a perfect solution due to the added appearance of hard lines, it was a better solution than allowing gaps in the stroke.

![interpolation](https://user-images.githubusercontent.com/57042424/189247844-f67f8956-b170-49e1-8233-19c0b8d9b937.jpg)

# Surface Drawing
Drawing on the surface of an object uses raycasts to determine the UV coordinate of the point currently being drawn. Because the basic implementation would simply draw a straight line between any two points in UV space, it would run into issues any time there was a UV break, as demonstrated below:

![uv breaks 1](https://user-images.githubusercontent.com/57042424/189247771-9fff3ac5-e9da-4d3f-834c-7f5e59e43a6b.png)
![uv breaks 2](https://user-images.githubusercontent.com/57042424/189247796-b4f7d094-54b0-49e1-86fd-feb0ad6002c2.png)
![uv breaks 3](https://user-images.githubusercontent.com/57042424/189247807-26240ea5-e94b-4758-8e8c-79b413b17c56.png)

To remedy this, the vertex indices of the previous tri drawn on are stored and compared against those of the new stroke. If all of them are the same (meaning it is the same tri) or there are at least two matches (meaning it is a neighboring tri), the stroke can be continued as usual. If there aren't at least two matches, the stroke interpolation must be halted and resumed at the new location. In future implementations, it is possible that a smoother line could be drawn without having to halt the stroke completely.

![tri match](https://user-images.githubusercontent.com/57042424/189247894-950f397d-0768-49a2-82a6-6b5e8e9131ba.png)

It should be noted that this also introduced potential issues if the distance from the last point drawn happened to skip over more than two tris. The current solution for this is to check every screen-space pixel in the line between two desired points to detect changes in the tri. This could be improved in the future with a quick-search-esque implementation of searching through the pixels or perhaps something more advanced.
