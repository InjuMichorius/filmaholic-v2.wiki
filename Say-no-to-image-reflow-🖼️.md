# Problem
Reflow happens when the size of an element on the page changes. Browsers lazy load images by default. Until an image starts to load, the browser doesn’t know the dimensions of the image. So, on render the image causes reflow. 

# Solution
If we know the specific dimensions of the image, we can concluded these in our HTML file. This makes the img element occupy the desired space.

**So instead of this**

``html
<img src="/myImage.jpg" class="content-image">
``

**We should use this**

``html
<img src="/myImage.jpg" class="content-image" width="15" height="10">
``

### Sources
De Voorhoede. (2016, 17 november). Say no to image reflow | De Voorhoede. www.voorhoede.nl. https://www.voorhoede.nl/nl/blog/say-no-to-image-reflow/