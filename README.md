# CUDA-Batch-Image-Processing

# GPU-Accelerated Batch Image Processing Using CUDA

## 1. Project Overview

This project demonstrates GPU-accelerated image processing using NVIDIA CUDA and C++. It processes multiple RGB images using parallel computation on the GPU.

The main objective is to understand how GPU computing can be used to perform image-processing operations efficiently.

## 2. Technologies Used

- C++
- NVIDIA CUDA
- CUDA C/C++ Kernels
- Makefile
- Linux Environment

## 3. Project Features

- Batch processing of multiple images
- RGB-to-grayscale conversion
- 3×3 Box Filter for image smoothing
- GPU memory allocation and management
- CPU-to-GPU and GPU-to-CPU memory transfers
- Saving processed images in PGM format

## 4. CUDA Implementation

The project uses two CUDA kernels:

### RGB-to-Grayscale Conversion

Converts RGB images into grayscale images using parallel GPU processing.

### 3×3 Box Filter

Applies a 3×3 averaging filter to smooth the grayscale images and reduce noise.

The program uses CUDA memory operations such as `cudaMalloc` and `cudaMemcpy` to manage data transfers between CPU and GPU memory.

## 5. Project Structure

```text
CUDA-Batch-Image-Processing/
│
├── src/
│   └── main.cu
│
├── input/
│   ├── sample_gradient.ppm
│   └── sample_checker.ppm
│
├── results/
│
├── Makefile
├── run.sh
├── README.md
└── .gitignore
```

## 6. How to Compile and Run

### Requirements

- NVIDIA CUDA Toolkit
- CUDA-compatible NVIDIA GPU
- Linux environment
- NVIDIA GPU drivers

### Step 1: Clone the Repository

```bash
git clone https://github.com/Susmitha2007/CUDA-Batch-Image-Processing.git
```

### Step 2: Open the Project Directory

```bash
cd CUDA-Batch-Image-Processing
```

### Step 3: Compile and Execute

```bash
chmod +x run.sh
./run.sh
```

Alternatively, compile using:

```bash
make
```

Run the executable using:

```bash
./batch_image_processing input results
```

## 7. Input and Output

**Input:** RGB images in PPM (P6) format.

**Output:** Processed grayscale images in PGM format.

The program performs grayscale conversion and 3×3 box filtering on the input images.

## 8. Learning Outcomes

Through this project, I learned:

- Fundamentals of GPU programming using CUDA.
- How CUDA kernels perform parallel computations.
- GPU memory allocation and data transfers.
- Image-processing operations using CUDA.
- Compiling and executing CUDA applications.
- Organizing a CUDA project using Makefiles and shell scripts.

## 9. Conclusion

This project helped me understand the practical applications of GPU acceleration in image processing. It provided hands-on experience with CUDA programming, parallel execution, and GPU memory management.

## 10. Future Enhancements

- Support for additional image formats.
- Implement more image-processing filters.
- Compare CPU and GPU execution times.
- Process larger image datasets.
- Develop a graphical user interface.

---

**Project Author:** Susmitha  
**Project Domain:** GPU Computing and Image Processing  
**Programming Language:** C++ with NVIDIA CUDA
