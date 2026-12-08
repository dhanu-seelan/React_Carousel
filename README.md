# Ex05 Image Carousel

## Date:

## AIM

To create a Image Carousel using React

## ALGORITHM

### STEP 1 Initial Setup:

Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:

Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:

Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:

The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:

Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM

## App.css

```
.container {
  text-align: center;
  margin-top: 50px;
}


h1 {
  color: darkblue;
}


.carousel {
  width: 500px;
  height: 300px;
  margin: auto;
  overflow: hidden;
  border-radius: 10px;
}


.carousel-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}


.buttons {
  margin-top: 20px;
}


button {

  padding: 10px 20px;
  margin: 10px;

  font-size: 16px;

  cursor: pointer;

  background-color: blue;
  color: white;

  border: none;
  border-radius: 5px;

}


button:hover {

  background-color: darkblue;

}
```

## App.Jsx

```
import { useState } from "react";
import image1 from "./assets/image1.jpg";
import image2 from "./assets/image2.jpg";
import image3 from "./assets/image3.jpg";
import "./App.css";

function App() {
  const images = [image1, image2, image3];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex((currentIndex + 1) % images.length);
  };

  const previousImage = () => {
    setCurrentIndex((currentIndex - 1 + images.length) % images.length);
  };

  return (
    <div className="container">
      <h1>Image Carousel</h1>

      <div className="carousel">
        <img
          src={images[currentIndex]}
          alt="carousel"
          className="carousel-image"
        />
      </div>

      <div className="buttons">
        <button onClick={previousImage}>Previous</button>

        <button onClick={nextImage}>Next</button>
      </div>

      <p>
        Image {currentIndex + 1} of {images.length}
      </p>
    </div>
  );
}

export default App;

```

## index.css

```
body {

  margin: 0;

  font-family: Arial, sans-serif;

  background-color: #f2f2f2;

}


#root {

  width: 100%;

}
```

## main.jsx

```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>,
);

```

## OUTPUT

![alt text](<Screenshot 2026-12-08 103541.png>)
![alt text](<Screenshot 2026-12-08 103736.png>)
![alt text](<Screenshot 2026-12-08 103755.png>)

## RESULT

The program for creating Image Carousel using React is executed successfully.
