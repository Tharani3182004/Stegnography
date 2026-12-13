# 🔐 Image Steganography Using C

A **Steganography Project** developed using C programming that demonstrates how to hide secret text data inside a BMP image using the Least Significant Bit (LSB) technique.

The application supports both encoding and decoding operations, allowing users to embed confidential text information into an image and retrieve it later without significantly changing the image's appearance.

## 🚀 Features

- **Encode Secret Data** – Hide secret text files inside BMP images.
- **Decode Secret Data** – Extract hidden information from a stego image.
- **LSB Technique** – Implement Least Significant Bit manipulation for data embedding.
- **Magic String Validation** – Identify whether an image contains hidden data.
- **File Extension Handling** – Store and retrieve the secret file extension.
- **File Size Management** – Encode and decode the size of secret data.
- **Image Capacity Validation** – Check whether the source image can accommodate the secret data.
- **Command-Line Interface** – Perform encoding and decoding through command-line arguments.

## 🛠️ Technologies & Concepts

- C Programming
- File Handling
- Structures and Functions
- Pointers
- Arrays and Strings
- Command-Line Arguments
- Binary File Operations
- Bitwise Operators
- Least Significant Bit (LSB) Technique
- BMP Image Processing

## 📂 Project Structure

```text
STEGNOGRAPHY.C/
│
├── 1-References/
│   ├── Reference BMP images
│   ├── Hexadecimal reference files
│   └── Design documents
│
├── 2-OutputImages/
│   └── Output screenshots
│
├── 3-Design/
│   └── Flowchart
│
├── 4-SkeletonCode/
│   ├── main.c
│   ├── encode.c
│   ├── encode.h
│   ├── decode.c
│   ├── decode.h
│   ├── common.h
│   └── types.h
│
└── README.md
```

## ⚙️ How to Compile and Run

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate to the source directory**

```bash
cd STEGNOGRAPHY.C/4-SkeletonCode
```

**3. Compile the source files**

```bash
gcc main.c encode.c decode.c -o steganography
```

**4. Run Encoding**

```bash
./steganography -e beautiful.bmp secret.txt stego.bmp
```

**5. Run Decoding**

```bash
./steganography -d stego.bmp
```

## 📌 Available Operations

| Command | Description |
|---|---|
| `-e` | Encode secret data into a BMP image |
| `-d` | Decode hidden data from a stego image |

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the fundamentals of image steganography.
- Implementing the Least Significant Bit (LSB) technique.
- Working with bitwise operators and binary data.
- Understanding BMP image file structure.
- Performing file read and write operations.
- Implementing encoding and decoding algorithms.
- Working with structures, pointers, and command-line arguments.
- Improving debugging and problem-solving skills.

## 👩‍💻 Author
Tharani

C Programming | Embedded Systems Enthusiast
