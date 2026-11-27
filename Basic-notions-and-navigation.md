# Basic notions and navigation

When you open a project, Ọkpan shows its **Overview** page. This page explains how the screen is organised and where to find things.

The screenshots come from a project that is already full of data. To explore one yourself, see [Download a sample project](Getting-started#download-a-sample-project).

![A project in Ọkpan](images/navigation-01-project-overview.png)

The screen has four parts:

1. **At the top:** the project name on the left, which opens the project menu, and the switch between **Data editor** and **Website preview** in the centre.
2. **On the left:** the side menu, with everything you can do in the project.
3. **In the middle:** the page you are working on. When you open a project, this is the **Overview**.
4. **On the right of the Overview:** the **Recent activity** list.

---

## The project menu

Click the **project name** at the top left to open the project menu:

![The project menu](images/navigation-02-project-menu.png)

- **All projects**: go back to the start screen and your list of projects.
- **New project**: start another project. See [Create a new project](Getting-started#create-a-new-project).
- **Edit project info**: change the details you entered when you created the project, such as the title and description.
- **Get project sharing ID**: get the code other people need to join your project. See [Join a project](Getting-started#join-a-project).
- **Delete project**: remove the project.

---

## Data editor and Website preview

The switch at the top of the screen lets you move between two views of the same project:

![The switch between Data editor and Website preview](images/navigation-03-data-editor-website-preview.png)

- **Data editor**: where you work on your data. You add and edit institutions, objects and connections here. This is the view you use most of the time.
- **Website preview**: shows how your data will look on the website Ọkpan builds from your project. Use it to check your work as visitors will see it.

You can switch back and forth at any time. Nothing changes in your data when you do.

---

## The side menu

The side menu on the left is divided into four groups.

### Your content

- **Overview**: the summary page of the project (see below).
- **Institutions**: the museums, archives and libraries where objects are held. Each institution keeps its own objects, media and import settings together. See [Institutions](Institutions).
- **Objects**: all the objects in your project, from every institution. You can search, sort and filter them. See [Objects](Objects).
- **Connections**: the knowledge you link to objects, such as Indigenous designations, places or people, organised in connection types. See [Connections](Connections).

### Add content

Quick actions to add new content to the project:

- **Add institution**: add a new institution. See [Add an institution](Institutions#add-an-institution).
- **Add object**: add a single object by hand. See [Add an object](Objects#add-an-object).
- **Import data**: add many objects at once from a file. See [Import data from an institution](Import-data-and-mapping#import-data-from-an-institution).
- **Import media**: add images and link them to their objects automatically. See [Import media](Import-data-and-mapping#import-media).

### Publish

Everything you need to share your work outside Ọkpan:

- **Website settings**: the website's title, description, logo, and which objects it shows. See [Website settings](Publish-your-work#website-settings).
- **Export website**: create the files of the website, ready to put online. See [Export website](Publish-your-work#export-website).
- **Export data**: save your data as a CSV, JSON or SQL file that others can reuse. See [Export data](Publish-your-work#export-data).

See [Publish your work](Publish-your-work).

### Settings

Click **Object fields** or **Project settings** to open their options.

**Object fields**: the information each object can have. See [Object fields](Object-fields).

- **Mapping fields**: the shared fields that institutions' data is matched to when you import it. See [Mapping fields](Object-fields#mapping-fields).
- **Custom fields**: your own extra text fields, for information the institutions' data doesn't include. See [Custom fields](Object-fields#custom-fields).

**Project settings**: settings for the whole project. See [Project settings](Project-settings).

- **General settings**: the project's title, description and languages.
- **Share project**: make the project multi-user, get the project link and manage the password.
- **Export project**: save the whole project as a .dctx file, for example to keep a copy or move it to another computer.
- **Back-ups**: automatic and manual snapshots of your project, to go back if something goes wrong.

---

## The Overview page

The Overview gives you a quick picture of the whole project.

### The summary cards

The four cards at the top count what is in the project:

- **Objects**: how many objects the project has. Underneath, you see what percentage of them are **completed**. Every object starts as a **Draft**. You mark it as completed when its information is ready. See [Draft and Completed](Objects#draft-and-completed).
- **Media files**: how many images and other media files the project has. Underneath, Ọkpan tells you whether they are all linked to an object. If some aren't, see [Link a media file to an object](Institutions#link-a-media-file-to-an-object). In other parts of Ọkpan, media files are also called **assets**.
- **Institutions**: how many institutions the project has.
- **Relations**: how many links there are between objects and connections.
  <!-- TO CHECK: confirm what "Relations" counts -->

### Recently edited objects

The last objects you or your team worked on. Each card shows:

- the object's images (use the arrows **‹ ›** to browse them)
- its number or identifier
- the institution it belongs to
- its status: **Draft** or completed

Click a card to open the object, or click **View all objects** to see the full list.

### Recent institutions

The institutions you worked on most recently. Each card shows the institution's name, its city and country, and how many objects and assets it holds.

Click a card to open the institution, or click **View all institutions** to see them all.

### Recent activity

A list of the latest changes made to the project: **who** did **what**, and **when**. For example, *"Giorgio created 170 objects in Metropolitan Museum of Art, 15 days ago"*.

This is especially useful when you work with other people, because you can see what has changed since you last opened the project.

---

## Key concepts

The main words used in Ọkpan and in this guide, in alphabetical order.

| Word | What it means |
|---|---|
| **Back-up (snapshot)** | A copy of the project at a certain moment, kept inside Ọkpan, that you can go back to. See [Back-ups](Project-settings#back-ups). |
| **Completed** | The status of an object whose information is ready. See [Draft and Completed](Objects#draft-and-completed). |
| **Connection** | A piece of knowledge, such as an Indigenous designation, a place or a person, recorded once and linked to all the objects it concerns. See [Connections](Connections#what-is-a-connection). |
| **Connection type** | A group of connections of the same kind, for example *Edo Designation*. See [Add a connection type](Connections#add-a-connection-type). |
| **Custom field** | A text field you create yourself, for information the institutions' data doesn't include, for example *Notes*. See [Custom fields](Object-fields#custom-fields). |
| **Data mapping** | Matching the columns of an institution's file to the fields of Ọkpan, so that information from different institutions ends up in the same place. See [Match your data](Import-data-and-mapping#3-match-your-data). |
| **Data source** | A file of data you imported from an institution, with a record of where it came from. See [Data sources](Institutions#data-sources). |
| **.dctx file** | The file format of an Ọkpan project, used to export, import and share whole projects. See [Export project](Project-settings#export-project). |
| **Default language** | The main language of the project, chosen when you create it. It can't be changed, but you can add others. See [Add a language](Project-settings#add-a-language). |
| **Draft** | The status of a new object, while its information is still being worked on. See [Draft and Completed](Objects#draft-and-completed). |
| **Institution** | A museum, archive or library where objects are held today. Every object belongs to one. See [Institutions](Institutions). |
| **Mapping field** | One of the shared fields of Ọkpan, such as *material* or *date made*, that institutions' data is matched to. See [Mapping fields](Object-fields#mapping-fields). |
| **Mapping template** | A saved data mapping, reused when you import data from the same institution again. See [Data mapping](Institutions#data-mapping). |
| **Media (assets)** | Images and other files linked to objects. See [Link a media file to an object](Institutions#link-a-media-file-to-an-object). |
| **Multi-user project** | A project shared with other people, who can work on it at the same time. See [Share project](Project-settings#share-project). |
| **Object** | A cultural item you are researching and documenting. See [Objects](Objects#what-is-an-object). |
| **Object identifier** | The field that gives each object a unique code, such as its inventory number. Ọkpan uses it to tell objects apart. See [Choose your object identifier](Import-data-and-mapping#4-choose-your-object-identifier). |
| **Project** | Your workspace in Ọkpan, with all its institutions, objects, connections and settings. See [Getting started](Getting-started). |
| **Source data** | The information about an object exactly as it came from the institution. See [Source data](Objects#source-data). |
| **Static website** | The website Ọkpan builds from your project: a folder of files you can put online anywhere. See [Publish your work](Publish-your-work). |
| **Visibility on website** | The setting that decides whether a field or connection type appears on the published website. See [Object fields](Object-fields) and [The published website](The-published-website). |
| **Website preview** | A view of how the published website will look with your current data. See [Data editor and Website preview](#data-editor-and-website-preview). |

---

**Next step:** [Institutions](Institutions)
