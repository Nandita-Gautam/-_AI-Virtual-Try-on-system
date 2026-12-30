# Major-Project
# AI Virtual Try on System
AI-Powered Virtual Try-On System

An end-to-end deep learning application that allows users to virtually try on clothing items on a target person image, preserving body pose, proportions, and garment details.

Overview

Online shoppers often struggle to visualize how apparel will fit before purchasing. This project uses computer vision and deep learning techniques to align and overlay target garments onto a person's image realistically, built and documented in Jupyter Notebook.

Key Features

• Human Pose & Parsing: Extracts body keypoints and clothing segmentation masks to accurately map body structure.
• Garment Alignment: Warps and fits the target garment to match the user's posture and silhouette.
• Image Synthesis: Blends the warped garment seamlessly onto the target person while preserving natural lighting and background details.

Tech Stack

• Language: Python
• Deep Learning & CV: PyTorch, OpenPose, OpenCV, NumPy
• Environment: Jupyter Notebook

How to Run

1. Clone the repository to your local machine.
2. Install the required dependencies (torch, opencv-python, numpy, matplotlib).
3. Open the main .ipynb file in Jupyter Notebook or Google Colab.
4. Upload a sample person image and a target garment image, then run the cells sequentially to generate the try-on output.

Results & Demo

(Tip: Drag and drop 1–2 side-by-side screenshots here showing the input person, target garment, and final output.)

Future Improvements

• Optimize inference speed for near real-time try-on.
• Expand support for more garment categories (outerwear, dresses, and patterned fabrics).
• Deploy the model as an interactive web app using Streamlit.

Project Type & My Role

Developed collaboratively as a [Number]-member B.Tech CSE (AI) team project, where I served as the Team Leader and led the Backend Development.
My Contributions:
• Team Leadership: Defined the overall system architecture, delegated tasks across team members, tracked milestones, and ensured smooth end-to-end delivery.
• Backend Development: Built and managed the core backend pipeline to handle image inputs, run model inference, and process output generation reliably.
• System Integration & Testing: Connected the deep learning modules (pose estimation, garment warping, and synthesis) into a unified workflow and debugged end-to-end execution.

Author

Nandita Gautam
B.Tech CSE (AI) Graduate | Data Analyst & Python/ML Developer
