# This is the wiki for 1.1.5 MDT Editor Epub export change

### Step 1:
<img width="934" height="909" alt="image" src="https://github.com/user-attachments/assets/43f9f601-8adf-48e5-9756-79eeca929ed7" />

After export, it'll export a zip file with chapter file inside

### Step 2:

<img width="682" height="307" alt="image" src="https://github.com/user-attachments/assets/c4e2a2fa-c6e3-499f-bf07-87fc2abe9956" />

After choosing Creation Tool, click the configuration option

Preview:

<img width="959" height="394" alt="image" src="https://github.com/user-attachments/assets/6d4777b6-3265-4161-a9b6-d10f5fa039dd" />

Template:

<img width="713" height="913" alt="image" src="https://github.com/user-attachments/assets/0fcc499b-b932-4049-878a-8924a1f9eed1" />

Information:

"Tạo mới từ template gốc":Create template file with full menu at template

"Xuất file configuration.json"/"xuất file sách (ZIP)":Option to export(configuration only(import manually to the zip or export with the zip

"Chọn ảnh bìa mới":Pick the Cover Image for the Zip

"Thêm_something" button: add the data for the configuration file

"Xoá": Delete the data

"TOC Name":The Folder field is the name of folder(must be matched the folder name and key folder name), the "Tên hiển thị" field is display name of that sub-ToC

"Tên thể loại": One genre per line,click "thêm thể loại" too add genre

"Nội dung giới thiệu": The Description of the EPUB,click "Thêm dòng mô tả" to add description line

"Generate_in_Book": Add 1-3 sub option(ToC/Cover/Desc),click "Thêm Generate" to add the option

"Custom ToC": Enable to turn on this option(advanced option,if you want to export with your custom index,you can turn on this options.

"Key hiển thị": The display name of the custom ToC

"file location": The destination of the xhtml/html file

"thêm chapter": Add the custom index chapter

"Thêm ToC Block": Add the custom folder

### Step 3:

<img width="661" height="888" alt="image" src="https://github.com/user-attachments/assets/a9c47997-0174-49b2-b444-94dacb649ba7" />

Add the ZIP file that has the configuration file after export

Once the ZIP file is imported, if the progress bar displays as follows, it is ready:

<img width="678" height="76" alt="image" src="https://github.com/user-attachments/assets/3e03b5bd-93bc-46ed-b3d4-6d0f09bb23a8" />

### Preview with a blank configuration file:

<img width="661" height="635" alt="image" src="https://github.com/user-attachments/assets/c6802263-6d7e-4e86-924e-4907d691a2b3" />

### Preview with the Configuration File Information:

<img width="654" height="346" alt="image" src="https://github.com/user-attachments/assets/06db21f0-06f7-4d5c-8d35-33114be43614" />

After import,scroll to end of page,that will display like this:

<img width="1302" height="405" alt="image" src="https://github.com/user-attachments/assets/8a2cbbb5-e947-4c74-bc7d-016f2fb1179f" />

Click Generate EPUB->Export EPUB to download the EPUB file

[configuration_template.json](https://github.com/user-attachments/files/29667366/configuration_template.json)

For the template manual edit, download this file and configure it manually.

Note:If install manually, you need add file manually(cover image,folder,......)