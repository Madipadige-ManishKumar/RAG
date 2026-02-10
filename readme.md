# Project Setup & Execution Guide

## Prerequisites

Ensure you have the following installed before proceeding:

* Python 3.8 or higher
* pip (Python package manager)

---

## 1️⃣ Create the `.env` File

In the root directory of the project, create a file named `.env` and add your API key in the following format:

```
apikey=your_api_key_here
```

> **Important:** Do not share this file publicly or commit it to version control.

---

## 2️⃣ Install Dependencies

Run the following command in your terminal from the project root directory:

```bash
pip install -r requirements.txt
```

This will install all required Python packages for the project.

---

## 3️⃣ Add Your PDF Files

Place all the necessary PDF documents inside the `./pdfs` directory:

```
./pdfs/
   ├── document1.pdf
   ├── document2.pdf
   └── your_files_here.pdf
```

Ensure that this folder exists before running the script.

---

## 4️⃣ Run the Application

Execute the main script using:

```bash
python main.py
```

If everything is set up correctly, the application should start without errors.

---

## Troubleshooting

If you encounter issues:

* Verify that `.env` exists and contains a valid API key.
* Ensure all dependencies are installed successfully.
* Confirm that the `./pdfs` folder contains at least one valid PDF.
* Check Python version compatibility.

For further assistance, refer to the project documentation or contact the maintainer.
