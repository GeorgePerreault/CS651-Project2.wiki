Our web application allows users to submit photos/images of their artwork and it would provide insights based on the image, such as themes, colors, or emotions, as well as generate stories and images based on the submitted images and derived details.

The idea being that an artist who is struggling with a block or indecision in their creative process can submit a piece of their art to the web application. The details could be used to help prompt Gemini (along with the original image) which would then generate a story that could be used to further give direction for the user. The output would also generate a five page story book based on the submitted image and the story would be given in a five act structure: introduction, rising action, twist, climax, and resolution. Users can then save their image analyses and stories for future reference.

![image3](https://github.com/user-attachments/assets/b0216f0e-f417-4bd4-9bc6-fa2abbbd0fec)

This is the application's entry point, where users can upload a picture for analysis using the Vision API. The ultimate goal is to fetch photos from a Pinterest profile, but for now, users can manually upload images for demonstration purposes.

![image](https://github.com/user-attachments/assets/d8a1c4e7-4d34-4884-bb0c-6b6fb76ad0e2)

Once the analysis is complete, it detects faces, objects, text, landmarks, and logos, then sends the data to Gemini to generate a compelling story. We use a structured prompt to ensure the story follows a clear narrative, including an introduction, rising action, a twist, climax, and resolution, all inspired by the artwork's details.

Prompt - const prompt = "Create a compelling fictional story based on the artwork's analysis.  
- **Introduction**: Set the scene using colors, landmarks, and labels. Introduce characters based on emotional cues.  
- **Rising Action**: Define the character's goal, obstacles, and supporting elements.  
- **Twist**: Introduce an unexpected change that deepens emotional complexity.  
- **Climax**: Build up to the protagonist's biggest challenge.  
- **Resolution**: Conclude the journey, tying it back to the artwork’s themes.

![image](https://github.com/user-attachments/assets/54a13559-201e-4c68-9654-93e3ab178c2d)

Now that we have divided the story into sections, we will generate an image for each section by sending it to the Gemini API. We are using the Gemini 2.0 Flash experimental image model, which can produce both text and images.

here is the screenshot
![image](https://github.com/user-attachments/assets/9be278ec-8ece-42e0-9199-28136a2baf92)

The idea is to pass the story sections to the Gemini API to generate a slideshow of images, with an AI lifelike voice narrating the story while displaying the images.

here is the mockup for the slideshow

![image](https://github.com/user-attachments/assets/b381a21d-2847-40fd-a19b-5ef7698af62c)



