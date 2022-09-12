# Spacing Stroke Points
One of the main issues that became immediately visible when first designing this system was that the appearance of a stroke was directly tied to the frame rate of the engine and the speed of the cursor. The solution was to track the distance traveled since the last point and only draw a new one past a certain threshold. This feature is called "Spacing" in the drawing settings and can be tuned to the desired distance or turned off completely.
![spacing picture](https://user-images.githubusercontent.com/57042424/189247668-d73af66e-e42b-4ef4-8747-a6aedeb1b38b.png)

This solution was not perfect though. If the cursor traveled further than the threshold distance in one frame, it would essentially skip any point that would have been drawn. The solution was to store new points in a queue and add multiple points to the queue if the distance traveled was too great. While not a perfect solution due to the new appearance of hard lines, it is preferable to have gaps in the stroke.
![interpolation](https://user-images.githubusercontent.com/57042424/189247844-f67f8956-b170-49e1-8233-19c0b8d9b937.jpg)

![uv breaks 1](https://user-images.githubusercontent.com/57042424/189247771-9fff3ac5-e9da-4d3f-834c-7f5e59e43a6b.png)
![uv breaks 2](https://user-images.githubusercontent.com/57042424/189247796-b4f7d094-54b0-49e1-86fd-feb0ad6002c2.png)
![uv breaks 3](https://user-images.githubusercontent.com/57042424/189247807-26240ea5-e94b-4758-8e8c-79b413b17c56.png)
![tri match](https://user-images.githubusercontent.com/57042424/189247894-950f397d-0768-49a2-82a6-6b5e8e9131ba.png)
