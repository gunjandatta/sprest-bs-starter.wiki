### [[Previous Step|Step 3]]

# Demo

## Upload Solution Assets

![Upload Assets](https://github.com/gunjandatta/sprest-bs-starter/blob/master/assets/images/upload-assets.png)

* index.html - Uploaded from the solution ```assets``` folder
* project.js - Uploaded from the solution ```dist``` folder
* test.aspx - Created in the next step

## Add Solution To Page

The first step is to create a classic wiki or webpart page. Go to the "Pages" library and select "New" -> "Web Part Page" to create a classic webpart page.

### Manual

#### 1) Edit the classic wiki or webpart page

#### 2) Add a content editor webpart

#### 3) Edit the content editor webpart

#### 4) Set the "Content Link" property to the relative url of the index.html file

### JavaScript

#### 1) Access the browser console window (F-12 or Ctrl+Shift+I)

#### 2) Reference the solution

```var s=document.createElement("script"); s.src="/clientsideassets/solution/project.js"; document.head.appendChild(s);```

#### 3) Add Solution to Page

The global variable name was defined in the ```src/strings.ts``` file.

```MyProject.Configuration.addToPage("/clientsideassets/solution/test.aspx");```

![Add Solution](https://github.com/gunjandatta/sprest-bs-starter/blob/master/assets/images/add-solution.png)

### Solution

![Solution](https://github.com/gunjandatta/sprest-bs-starter/blob/master/assets/images/solution.png)

## Start Coding

That's it. You're now setup to start coding your SharePoint solution.