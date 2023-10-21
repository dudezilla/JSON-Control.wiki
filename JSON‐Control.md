JSON-Control 

Takes JSON as input and renders a control, where the control's current value is available under a global data structure.

For example - "a text field that contains only numbers between 1-999, and the field is initialized with a default value of 255"
You can recursively reserialize the topmost control back into JSON and pass that structure back to another device. 

Another Example: 
A Raspberry Pi may look to a URL https://gui.camera.example.com/?cameraID ... 
If the Pi has a network connection, then it can pull a configuration through an HTTP request and alter its operating parameters.

So a form is displayed to the USER with ACCEPTABLE defaults. - The form was generated using a serialization of the "Camera" software. The user modifies the form. A client on the computer running the "Camera" software monitors the URL https://gui.camera.example.com/?cameraID for changes and destroys and instantiates the camera with the new parameters.
