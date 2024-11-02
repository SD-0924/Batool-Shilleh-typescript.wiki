### **GitHub Wiki Page: Crop Image**

#### **1. Description**

The **cropImage** functionality of the Image Processing API allows users to crop images based on specified dimensions and coordinates. This feature is essential for applications where image framing or adjusting the visible area of an image is required. Users can upload an image, specify the cropping parameters, and receive the cropped image as a response.

**Key Features:**
- Upload an image to be cropped.
- Specify crop dimensions (width, height) and coordinates (x, y).
- The cropped image is returned in the original format or as specified.

#### **2. Routes APIs**

The API for cropping images is defined under a specific route within the application. Below are the details of the routes related to the **cropImage** functionality.

### **Crop Image API Routes Table**

| **HTTP Method** | **Endpoint**           | **Description**                               | **Request Body**                                                                                                                                                              | **Success Response**                        | **Error Responses**                                                |
|------------------|------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|------------------------------------------------------------------|
| POST             | `/api/images/crop`    | Crops an uploaded image based on specified dimensions and coordinates. | ```json { "x": number, "y": number, "width": number, "height": number } ``` <br> **Headers**: `Content-Type: multipart/form-data` <br> Includes the image file upload. | HTTP 200 OK <br> (Returns the cropped image binary data) | HTTP 400 Bad Request <br> (e.g., "No file uploaded") <br> HTTP 404 Not Found <br> (e.g., "File not found") <br> HTTP 500 Internal Server Error |

### **Request and Response Examples**

- **Request Example:**
```http
POST /api/images/crop
Content-Type: multipart/form-data

--boundary
Content-Disposition: form-data; name="image"; filename="sample.jpg"
Content-Type: image/jpeg

<binary data>
--boundary
Content-Disposition: form-data; name="x"

100
--boundary
Content-Disposition: form-data; name="y"

50
--boundary
Content-Disposition: form-data; name="width"

200
--boundary
Content-Disposition: form-data; name="height"

150
--boundary--
```

- **Success Response Example:**
```http
HTTP/1.1 200 OK
Content-Type: image/jpeg

<binary data of cropped image>
```

- **Error Response Example:**
```json
{
  "error": "No file uploaded"
}
```
![Crop Image](https://github.com/user-attachments/assets/cfe350e8-8082-4256-b8d2-b8f63708f308)

