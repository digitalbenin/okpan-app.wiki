# Institutions

## What is an institution?

An **institution** is a museum, archive, library or other organisation where objects are held today. For example, the *Art Institute of Chicago* or the *Metropolitan Museum of Art*.

In Ọkpan, institutions are the starting point of your work:

- **Every object belongs to an institution.** That's why you need to add at least one institution before you can import or add objects.
- **Each institution keeps its own material together:** its objects, its images and other media, the files you imported from it, and the settings used to import them.

Why does Ọkpan organise things this way? Each institution describes its collection in its own way, with its own field names and formats. Keeping each institution's data and import settings separate lets you bring all of it into one project, while always knowing where each record comes from.

---

## The Institutions page

Click **Institutions** in the side menu to see all the institutions in your project.

![The Institutions page](images/institutions-01-list.png)

Each institution is shown as a card with:

- a few images of its objects
- its name
- its city and country
- how many **objects** and **media** files it holds in your project

From this page you can:

- **Search** for an institution by name.
- **Sort** the list, for example by name.
- **Add institution**: add a new one (see below).

Click a card to open the institution.

---

## Add an institution

You can add an institution from three places:

- the **Add institution** button on the Institutions page
- **Add institution** in the side menu, under *Add content*
- the **Add institution** card on the Overview of a new, empty project

The **Add New Institution** form opens. Fill in what you know:

![The Add New Institution form](images/institutions-08-add-institution.png)

| Field | What to write | Required? |
|---|---|---|
| **Institution Name** | The full name of the institution. | Yes |
| **Description** | A few sentences about the institution. | No |
| **Country** | The country where it is based. | No |
| **Location** | The city or place where it is based. | No |
| **Website** | The address of the institution's website. | No |
| **Other links** | Any other useful links, for example to its online collection. Click **Add Link** to add one. | No |

Click **Confirm** to save, or **Back** to leave without saving.

> **Several languages:** fields marked with a language code, such as **(en)** for English, can be written in more than one language. Use the language menu at the top right of the form (for example **English ▾**) to switch language and fill in the same fields in another language.

---

## The institution page

When you open an institution, you see its name, place and description at the top, and four tabs underneath: **Objects**, **Media**, **Data mapping** and **Data sources**. The number next to each tab tells you how many items it contains.

### Objects

All the objects that belong to this institution.

![The Objects tab of an institution](images/institutions-02-objects-tab.png)

Each card shows the object's image, its number or identifier, the institution, and its status: **Draft** or **Completed**.

You can:

- **Search** the objects.
- **Import data**: bring in many objects at once from a file. See [Import data and mapping](Import-data-and-mapping).
- **Add object**: add a single object by hand. See [Objects](Objects).
- Show only some objects with **All status** (for example, only drafts), **Sort** them, choose which information to show with **Select fields**, or narrow them down with **filters**.
- Switch between a **grid** of cards and a **list** with the two buttons on the right.

#### Work on several objects at once

Tick the box in the top right corner of each object you want to work on. The selected objects get a green border, and a row of buttons appears above them:

![Several objects selected](images/institutions-07-objects-selected.png)

- **Clear selection**: untick all the selected objects.
- **Change institution**: move the selected objects to another institution.
- **Change status**: mark the selected objects as **Draft** or **Completed** in one go.
- **Edit selected**: change some information of all the selected objects at once.
- **Delete selected**: remove the selected objects from the project.

This saves a lot of time when you need to make the same change to many objects, for example after an import.

When you click **Delete selected**, Ọkpan asks you to confirm and tells you how many objects will be deleted. Click **Confirm deletion** to go ahead, or **Cancel** to keep them. Deleted objects cannot be recovered.

![Confirm the deletion of the selected objects](images/institutions-11-delete-objects.png)

### Media

All the images and other media files imported for this institution.

![The Media tab of an institution](images/institutions-03-media-tab.png)

Under each file you see its name and whether it is **Linked** to an object.

You can:

- **Search** the files.
- **Import media**: add new files. See [Import data and mapping](Import-data-and-mapping).
- Use the **all** menu to choose which files to show:
  - **all**: every file
  - **Linked**: only files already linked to an object
  - **Not linked**: only files not yet linked to an object. Useful to find images that still need to be matched.

  ![The menu to show linked or not linked media](images/institutions-09-media-filter.png)

- Switch between **grid** and **list** view.

#### Link a media file to an object

Every image should be linked to the object it shows. Some files may end up **Not linked**, for example after an import. You can fix this by hand:

1. In the **Media** tab, choose **Not linked** in the **all** menu to find the files that still need an object.
2. Click a file to open it. On the right of the media page, under **Linked objects**, you see the objects it is linked to.

   ![A media file and its linked objects](images/institutions-12-media-page.png)

3. Click **Link to object**. A window opens with the list of objects in your project.
4. Use **Search objects** to find the right one, for example by its number, then click **Add** next to it. The button turns to **Added**. Each object also shows the media it already has, to help you choose.

   ![Select the object to link](images/institutions-13-link-media-to-object.png)

5. Click **Confirm**, then **Save**.

A media file can be linked to **more than one object**, for example a photograph that shows several objects together.

If a file was linked to the wrong object, click **Unlink media** under that object, then click **Save**. The change only takes effect once you save.

#### Information about a media file

Under the image, the media page shows the file's **size** and **import date**. Below that, under **Media metadata**, you can add information about the file itself:

- **Description**: what the image shows.
- **Copyright**: who owns the rights to the image and how it can be used.
- **Author**: who took the photograph or made the image.

![Media metadata](images/institutions-14-media-metadata.png)

Like other fields marked **(en)**, these can be written in several languages: use the language menu on the right to switch. Click **Save** to keep your changes.

To remove the file from the project, click **Delete media** at the bottom left.

### Data mapping

Every institution uses its own names for the information it records. One museum may call a field *title*, another *object name*. **Data mapping** tells Ọkpan how the fields in the institution's data match the fields of your project.

![The Data mapping tab of an institution](images/institutions-04-data-mapping-tab.png)

The mapping is saved as a **template**, so you can reuse it every time you import data from the same institution.

- On the left, under **Mapping templates**, you see the institution's templates. Click **Add template** to create a new one.
- Under **Template info**, you can give the template a name.
- Under **Template mapping**, each row links an **Institution field** (the name used in the institution's file) to one or more **Project fields** (the fields in your Ọkpan project):
  - Click **+** to choose a project field.
  - Click **×** on a project field to remove it.
  - Click the red **–** to remove the row.
  - Tick the **ID** box next to the field Ọkpan should use as the ID of each object, for example its inventory number.

At the bottom of the template:

![Add field, Delete template and Save template](images/institutions-16-template-save.png)

- **Add field**: add a new row, for a field that isn't in the list yet.
- **Save template**: save your changes. Remember to do this before leaving the page.
- **Delete template**: remove the template.

Templates are usually created while you import data. See [Import data and mapping](Import-data-and-mapping) for the full explanation.

### Data sources

A list of the files you have imported for this institution.

![The Data sources tab of an institution](images/institutions-05-data-sources-tab.png)

For each data source you see its **name**, the **date** it was imported and how many **objects** it contains. Click **import-data** to import a new file.

This is useful to keep track of where your records come from, especially when you import data from an institution more than once.

#### Describe a data source

Click a data source to open it. Here you can record where the data comes from and how it was obtained, so that you and others can understand and cite it later.

![A data source](images/institutions-15-data-source.png)

Under **Data source info**:

| Field | What to write | Required? |
|---|---|---|
| **Name** | A name that helps you recognise the file, for example *Metropolitan Museum Export*. | Yes |
| **Method** | How the data was obtained, for example downloaded from the museum's website or received by email from the curator. | No |
| **Notes** | Anything else worth knowing about this data. | No |
| **Date** | When the data was obtained. | Yes |
| **Language** | The language the data is written in. | No |
| **Contact** | The person or office who provided the data. | No |
| **Copyright** | Who owns the rights to the data and how it can be used. | No |

On the right you see when the data source was **created** and **last edited**, and the list of all the **linked objects** that came from this file.

Click **Save** to keep your changes, **Back** to leave without saving, or **Delete** to remove the data source.

<!-- TO CHECK: are there more fields below Copyright? What happens to the linked objects when a data source is deleted? -->

---

## Edit or delete an institution

On the institution page, click **Edit institution** at the top right. The same form you used to add the institution opens.

![Editing an institution](images/institutions-06-edit-institution.png)

- Change what you need and click **Confirm** to save.
- Click **Back** to leave without saving.
- Click **Delete** to remove the institution from the project.

### Deleting an institution

> **Be careful:** deleting an institution also permanently deletes **all its objects, media and data sources**. This cannot be undone.

When you click **Delete**, Ọkpan asks you to confirm and tells you exactly how many objects, media items and data sources will be deleted.

![Confirm deletion](images/institutions-10-confirm-deletion.png)

To go ahead, type the institution's name exactly as it appears, then click **Confirm and delete**. Click **Cancel** to keep the institution.

> **Want to keep some of the objects?** Move them to another institution before deleting: select them in the **Objects** tab and use **Change institution** (see [Work on several objects at once](#work-on-several-objects-at-once)). It's also a good idea to make a back-up of your project first. See [Project settings](Project-settings).

---

**Next step:** [Objects](Objects)
