Creating a new Editorial Toolbox of pre-built components, for drag and drop experiences, in Crownpeak DXM.  The components are fully customizable.

1.  In Crownpeak DXM, navigate to your_instance/Project/Component Library/Component Definitions/ and create a new Component Folder named, something like, '**Editorial Toolbox**'.
2.  Create a new folder in your 'Editorial Toolbox' folder and name it '**Icons**'.  Download the icons.zip file, unzip the contents and upload to the CMS in your new folder.
3.  For test purposes, I have included some images that are used by some of the components.  In your 'Editorial Toolbox' folder, create a new folder and name it '**Images**'.  Download the file test_images.zip file, unzip it and upload the files to your new Images folder.
4.  Create a new Component in the Editorial Toolbox and name it '**Accordion**'.  Copy the code from the accordion.html file and paste in **Form/Pattern** and hit **Save**.
5.  Select the component's Preview Content tab and set the default values of the fields.  Note, if you do not do this you will only be able to create empty components and this does not work very well in Inline mode.

![Accordion Content Preview Tab in Crownpeak DXM](https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/accordion_preview.png)

6.  Repeat step 4 for the '**Carousel**' component.

![Carousel Component ](https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/carousel_preview.png)

7.  Repeat step 4 for the '**Header**' component.

![Header component](https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/header_preview.png)

8.  Repeat step 4 for the '**Hero Image**' component.

![Hero Image component](https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/hero_image_preview.png)

9.  Repeat step 4 for the '**Parralax Banner**' component.

https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/parralax_preview.png

10.  Repeat step 4 for the '**Quotation**' component.

![Quotation component](https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/quote_preview.png)

11.  Repeat step 4 for the '**Vimeo Video**' component.

![Vimeo video component](https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/vimeo_preview.png)

12.  Repeat step 4 for the '**YouTube Video**' component.

![YouTube Video component](https://github.com/richiehamlyn/editorial-toolbox/blob/31ae6cdee7d12d505d4b816b0e5ed69219e92edf/wiki-images/youtube_preview.png)

Adding CSS for the components, in the CMS: Upload the **bootstrap-iso.css** file to a relevant place within your site (you will need to copy the path of the file for later).  The components will use this Bootstrap CSS that isolates its classes from any other usage of Bootstrap within your site (preventing conflicts).  You will see in some of the components that I have wrapped the HTML elements in a <div class="bootstrap-iso"> element.

In your output.aspx template (Drag & Drop enabled template) - Include the **bootstrap-iso.css** file so your components can read it.  For example:

/Staff Sandboxes/Richard Hamlyn/Surety - July 2021/Corporate Site/_Assets/css/bootstrap-iso.css
<%= ServicesOutput.RenderCSSLink("/your_instance/your_assets/your_css/bootstrap-iso.css") %> Note, update the CSS path to the file you uploaded in your instance!

Now that you have your Editorial Toolbox implemented inside the CMS, you can navigate to a page that is using a drag & drop-enabled template, switch to **Inline Editing** and open the **Components Panel** and then **Advanced** and you will see your Editorial Toolbox ready to go.