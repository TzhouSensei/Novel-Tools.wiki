# How to Export EPUB (v1.1.5)

This feature allows you to export your MDT project into a standard EPUB package in the v1.1.5 and before,

You can customize metadata, cover images, genres, descriptions, and the Table of Contents before generating the final EPUB(replaced old version because the metadata & other in the mdt-editor page).

## Step 1: Export Base Files
Once exported, the tool will generate a **ZIP file** containing the source chapter files inside.

<img width="934" height="909" alt="image" src="https://github.com/user-attachments/assets/43f9f601-8adf-48e5-9756-79eeca929ed7" />

## Step 2: Configure the Options
After choosing the **Creation Tool**, click on the **Configuration** option.

<img width="682" height="307" alt="image" src="https://github.com/user-attachments/assets/c4e2a2fa-c6e3-499f-bf07-87fc2abe9956" />

Preview:

<img width="959" height="394" alt="image" src="https://github.com/user-attachments/assets/6d4777b6-3265-4161-a9b6-d10f5fa039dd" />

Template:

<img width="713" height="913" alt="image" src="https://github.com/user-attachments/assets/0fcc499b-b932-4049-878a-8924a1f9eed1" />

### Interface Guide:

| UI Field / Button | Description |
| :--- | :--- |
| **"Tạo mới từ template gốc"** | Create a template file with a full menu based on the original template. |
| **"Xuất file configuration.json" / "xuất file sách (ZIP)"** | Export options: either export the configuration file only (requires manual import to the ZIP later) or export everything bundled in a ZIP file. |
| **"Chọn ảnh bìa mới"** | Select a new Cover Image for the ZIP/EPUB. |
| **"Thêm_something"** | Add data entries to the configuration file. |
| **"Xoá"** | Delete selected data entries. |
| **"TOC Name"** | • **Folder field:** Must strictly match both the folder name and key folder name.<br>• **"Tên hiển thị" field:** The display name for that sub-ToC. |
| **"Tên thể loại"** | Input one genre per line. Click **"Thêm thể loại"** to add. |
| **"Nội dung giới thiệu"** | The description/synopsis of the EPUB. Click **"Thêm dòng mô tả"** to add a new description line. |
| **"Generate_in_Book"** | Add 1–3 sub-options (ToC / Cover / Desc). Click **"Thêm Generate"** to apply. |
| **"Custom ToC"** | Toggle **ON** to enable advanced options if you want to export using a custom index. |
| **"Key hiển thị"** | The display name for the custom ToC. |
| **"File location"** | The target destination path of the `.xhtml` or `.html` file. |
| **"Thêm chapter"** | Add a custom index chapter. |
| **"Thêm ToC Block"** | Add a custom folder block. |

## Step 3: Import and Generate EPUB

<img width="661" height="888" alt="image" src="https://github.com/user-attachments/assets/a9c47997-0174-49b2-b444-94dacb649ba7" />

1. Upload the ZIP file that contains the exported configuration file.

2. After importing the ZIP file, check the progress. If it looks like the previews below, it is ready:

<img width="678" height="76" alt="image" src="https://github.com/user-attachments/assets/3e03b5bd-93bc-46ed-b3d4-6d0f09bb23a8" />

### Preview with a blank configuration file:

<img width="661" height="635" alt="image" src="https://github.com/user-attachments/assets/c6802263-6d7e-4e86-924e-4907d691a2b3" />

### Preview with the Configuration File Information:

<img width="654" height="346" alt="image" src="https://github.com/user-attachments/assets/06db21f0-06f7-4d5c-8d35-33114be43614" />

3. Scroll to the end of the page, where the following options will be displayed:

<img width="1302" height="405" alt="image" src="https://github.com/user-attachments/assets/8a2cbbb5-e947-4c74-bc7d-016f2fb1179f" />

4. Click **Generate EPUB** ➔ **Export EPUB** to download your final EPUB file.

📁 **Manual Configuration (`configuration_template.json`): [Download here](https://github.com/user-attachments/files/29667366/configuration_template.json)**
> If you prefer manual editing, download this file and configure it using a text editor. *Note: You will need to add all files (cover images, folders, etc.) manually into the package.*