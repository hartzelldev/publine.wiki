# Creating a New Project (Web UI)

This document outlines the steps to create a new project using the Web User Interface (Web UI).

## Steps to Create a New Project

1.  **Navigate to the New Project Page:**
    *   From the main dashboard, click on "Manage Projects".
    *   On the "Manage Projects" page, click the "Create New Project" button.
    *   Alternatively, you can directly access the `/new_project` route in your browser (e.g., `http://localhost:5000/new_project` if running locally).

2.  **Fill in Project Details:**
    *   You will be presented with a form to enter the following details:
        *   **Title:** The main title of your project (e.g., "My Awesome Book").
        *   **Author:** The author's name (e.g., "Jane Doe").
        *   **Copyright Year:** The year the copyright applies (e.g., "2023").

3.  **Configure Output Formats (Optional):**
    *   Below the basic details, you will find checkboxes to enable or disable different output formats for your project:
        *   **Enable PDF Output:** Check this box if you want to generate PDF versions of your project.
        *   **Enable EPUB Output:** Check this box if you want to generate EPUB (eBook) versions.
        *   **Enable HTML Output:** Check this box if you want to generate a static HTML website for your project.
    *   You can change these settings later in the project's layout settings.

4.  **Submit the Form:**
    *   After entering all the required details and selecting your preferred output formats, click the "Create Project" button.
    *   The system will create the necessary project structure and files on the server.
    *   You will then be redirected to the new project's dashboard, where you can begin adding chapters and further configuring your project.

## What Happens Next?

Once a project is created, a new directory will be set up under the `projects/` folder on the server. This directory will be named using a "slugified" version of your project title (e.g., "my-awesome-book"). This directory will contain:
*   `chapters/`: A folder to store your chapter content files.
*   `includes/`: A folder for project-specific assets like images, custom CSS, etc.
*   `prefs.json`: A file containing project-specific settings and preferences.
*   `socials.json`: A file to manage social media sharing and follow links for this project.

From the project dashboard, you can then proceed to:
*   Add and manage chapters.
*   Configure AI settings for summarization, character tracking, and social post generation.
*   Manage licenses.
*   Customize the layout for different output formats.
*   Publish your project to various formats (HTML, EPUB, PDF).
