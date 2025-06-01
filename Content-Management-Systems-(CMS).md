## Introduction

CMS are tools that make it easy for users to change the content of a website without the need of technical skills (html/CSS/JavaScript, or any framework built around those).

In this example, I am going to use WordPress, simply because it's one of the most widely used examples out there.

## Installation
### Step 1: create an empty Wordpress container.
* Open Docker Desktop, and click on `>_ Terminal` at the bottom of the window.

![Screenshot 2025-05-31 110255](https://github.com/user-attachments/assets/01f9c9b9-2bd0-4a67-b8be-d139c9c0e19d)

* In it: write `docker run --name <custom_name> -p <local_port you'd want to use, 8080:80 is fine> -d wordpress`
      ( -d ="detach", which makes it run in the background, "wordpress" makes it a WordPress container)

![Screenshot 2025-05-31 110334](https://github.com/user-attachments/assets/6700fe4b-c167-4739-803a-410882b384a9)

* Once it's all done, you'll have the WordPress container listed in the Containers tab of Docker Desktop:

![Screenshot 2025-05-31 110538](https://github.com/user-attachments/assets/9448be26-9473-49ce-a2b9-f9e9534567e5)

* From here, you could already go to [localhost:8080](localhost:8080) and continue from there, but it'll quickly ask you for database details, so...
* Next step: include a database.
  1. Open File Explorer, create a new folder somewhere, enter it, and rightclick -> New -> Text Document.
  2. Make sure that you can see the file extensions, here's where they hid the option in Windows 11:

![image](https://github.com/user-attachments/assets/54dbea40-5a92-45c0-9e01-946757d53938)

  3. Rename "New Text Document.txt" to "compose.yaml" (see 

   

