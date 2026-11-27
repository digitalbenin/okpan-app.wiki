# Objects

## What is an object?

An **object** is one of the cultural items you are researching and documenting: a sculpture, a plaque, a tool, a piece of jewellery, and so on.

In Ọkpan:

- **Every object belongs to an institution**: the museum, archive or library where it is held today. See [Institutions](Institutions).
- **An object has information**, such as its identifier and a description, **images and other media**, and **connections** to knowledge such as Indigenous designations, places or people.
- **An object has a status**: it starts as a **Draft** and becomes **Completed** when its information is ready.

You can add objects one by one, or many at once by importing a file from an institution. See [Import data and mapping](Import-data-and-mapping).

---

## The Objects page

Click **Objects** in the side menu to see **all the objects in your project**, from every institution. The number at the top left tells you how many there are.

![The Objects page](images/objects-01-grid.png)

From this page you can:

- **Search** for objects, for example by their identifier.
- **Import data**: add many objects at once from a file. See [Import data and mapping](Import-data-and-mapping).
- **Add object**: add a single object by hand.
- Click an object to open it.

### Grid and list view

Use the two buttons on the right to change how objects are shown.

- **Grid** shows a card for each object, with a large image, its identifier, its institution and its status. If an object has more than one image, use the arrows **‹ ›** to browse them.
- **List** shows a table, with a small image, the **Object ID**, the **Status** and the **Institution** of each object. It's useful to scan many objects quickly. Click an institution's name to open it.

![The Objects page in list view](images/objects-02-list.png)

### Show only drafts or completed objects

Use the **All status** menu to choose which objects to show:

- **All status**: every object
- **Draft**: only objects still being worked on
- **Completed**: only objects whose information is ready

![The status menu](images/objects-03-status-menu.png)

### Sort objects

Use the **Sort by** menu to choose the order of the objects:

- **Sort by date**: by when the object was last updated
- **Sort by created**: by when the object was added to Ọkpan
- **Sort by name**: by the object's name

Under **Order**, choose **Ascending** or **Descending**.

![The sort menu](images/objects-04-sort-menu.png)

### Show more information

Use **Select fields** to show more information on each object's card, for example when it was **Created at** or **Updated at**. This way you can see more details without opening each object.

![The Select fields menu](images/objects-05-select-fields.png)

### Filter objects

Click **Filter** to open the filters panel on the right. Use it to show only the objects that match what you're looking for:

- **Institution**: show only the objects of one or more institutions.
- **Institution mapped fields**: search the information imported from the institutions' files, across all institutions at once (see [below](#search-across-institutions-with-mapped-fields)).

![The filters panel](images/objects-06-filters.png)

Click **Reset all filters** to show all objects again, and **Close** to go back to the list.

#### Search across institutions with mapped fields

Each institution uses its own names for the same information. For example, one museum records materials in a field called *Materials*, another in *material_titles*. When you import their data, you [map](Institutions#data-mapping) both fields to the same Ọkpan field: **material**.

**Institution mapped fields** uses this to search all institutions at once. You choose the Ọkpan field, and Ọkpan looks in every institution field that is mapped to it, whatever it is called in the original file.

For example, to find all the objects made of wood, in any institution:

1. Click **Filter**, then **Institution mapped fields**.
2. In the box on the left, type what you're looking for: *Wood*.
3. In the menu on the right, choose the Ọkpan field to search in: **material**.

   ![Choose the field to search in](images/objects-17-mapped-fields-list.png)

4. To add another condition, click **Add new search**, for example *Brown* in **colour**. Objects must match **all** the searches: here, objects made of wood *and* brown in colour. Click **⊗** to remove a search.
5. Click **Apply filter**.

![Searching for wood in the material field](images/objects-16-mapped-fields-filter.png)

The number of objects updates, and the active filters appear above the list, for example **material: Wood**. Click **×** on a filter to remove it, or **Reset** in the panel to remove them all.

### Work on several objects at once

Tick the box in the top right corner of each object you want to work on. The selected objects get a green border, and a row of buttons appears above them:

![Several objects selected](images/objects-07-selected.png)

- **Clear selection**: untick all the selected objects.
- **Change institution**: move the selected objects to another institution.
- **Change status**: mark the selected objects as **Draft** or **Completed** in one go.
- **Edit selected**: change some information of all the selected objects at once.
- **Delete selected**: remove the selected objects from the project.

This saves a lot of time when you need to make the same change to many objects, for example after an import. The same buttons appear when you select objects in an institution's **Objects** tab.

When you click **Delete selected**, Ọkpan asks you to confirm and tells you how many objects will be deleted. Click **Confirm deletion** to go ahead, or **Cancel** to keep them. Deleted objects cannot be recovered.

![Confirm the deletion of the selected objects](images/institutions-11-delete-objects.png)

---

## Add an object

To add a single object by hand, click **Add object**. You find it on the Objects page, in an institution's **Objects** tab, and in the side menu under *Add content*.

![Add object](images/objects-15-add-object.png)

1. Write the **Object name**, for example its inventory number.
2. Choose the **Institution** it belongs to.
3. If you like, link its images under **Media**, add **connections** and fill in the **custom fields**. These work as described in [The object page](#the-object-page). **Link media** becomes available once you've chosen the institution.
4. Click **Save changes**. Click **Back** to leave without saving.

The new object starts as a **Draft**.

Both **Object name** and **Institution** are required. If the institution isn't in the project yet, add it first. See [Add an institution](Institutions#add-an-institution).

To add many objects at once, import a file instead. See [Import data and mapping](Import-data-and-mapping).

---

## The object page

Click an object, on the Objects page or in an institution, to open it. The object page shows everything Ọkpan knows about the object, and lets you change it.

![An object page](images/objects-08-object-page.png)

At the top you see the object's name and its **status**. On the right, under **About this object**, a menu lets you jump to each part of the page:

- [Basic info](#basic-info)
- [Media](#media)
- [Object connections](#object-connections)
- [Custom fields](#custom-fields)
- [Source data](#source-data)

Below it, under **Activity**, you see when the object was created and when it was last updated.

> **Remember to save:** when you change something on the object page, click **Save changes** at the bottom right.

### Draft and Completed

Every object starts as a **Draft**. When its information is ready, mark it as **Completed**: click the status label next to the object's name and choose **Completed**. You can switch it back to **Draft** at any time.

The status helps you and your team keep track of the work: on the Objects page you can show only drafts or only completed objects, and the [Overview](Basic-notions-and-navigation#the-overview-page) shows what percentage of objects are completed.

To change the status of many objects at once, see [Work on several objects at once](#work-on-several-objects-at-once).

The status also matters when you publish: in **Website settings** you can choose what to publish, for example leaving out the drafts. See [Choose what to publish](Publish-your-work#choose-what-to-publish).

### Basic info

- **Object name** (required): the name or identifier of the object, for example its inventory number.
- **Institution** (required): the institution the object belongs to. To move the object to another institution, choose it from the menu.

### Media

Under **Linked media** you see the images linked to the object.

- Click **Link media** to add one. In the **Select media** window, use **Search** to find the file, tick it and click **Save**. If the image isn't in Ọkpan yet, click **Upload image** to add it from your computer.
- Click **×** on an image to unlink it from the object. The file stays in the project.
- To change the order of the images, drag them by the arrows icon in their top left corner. When an object has more than one image, its card shows them as a carousel in this order, starting with the first.

![Select media](images/objects-09-link-media.png)

You can also start from the image instead of the object. See [Link a media file to an object](Institutions#link-a-media-file-to-an-object).

### Object connections

**Connections** link the object to knowledge that gives it meaning, such as an Indigenous designation, a place or a person. See [Connections](Connections).

![The connections of an object](images/objects-11-connections.png)

To add a connection:

1. Click **Add connection**.
2. Choose a type in the **All connection types** menu, or use **Search** to find the connection by name.
3. Tick the connections you want to add and click **Save**.

If the connection you need doesn't exist yet, click **Add new connection** to create it.

![Add a connection](images/objects-10-add-connection.png)

To remove a connection from the object, click **×** next to it.

### Custom fields

**Custom fields** are extra fields that your project uses to record its own research, for example **Notes**. They are the same for every object in the project. If the project has none, you see *No research fields found*.

![Custom fields](images/objects-12-custom-fields.png)

To create or change custom fields, see [Custom fields](Object-fields#custom-fields).

### Source data

**Source data** shows the information that came from the institution, exactly as it was in the imported file.

![Source data](images/objects-13-source-data.png)

For each **Institution field** (the name used in the institution's file) you see:

- below it, with an arrow (→), the project field it is mapped to, for example *Materials → material*
- on the right, its **Value** for this object, which you can correct if needed

This way you can always check where each piece of information comes from. To learn how fields are matched, see [Data mapping](Institutions#data-mapping).

#### More than one data source

Information about the same object can come from more than one place. For example, you may have the metadata published in the institution's online catalogue, and also a file the institution sent you directly.

Each data source is shown as a separate tab under **Institution data** (for example **Internal data** or **Public data**). Click **Add data source** to add another one to the object.

Click **⋮** next to a data source's name to:

- **Edit** it
- **Delete** it from the object

![The data source menu](images/objects-18-data-source-menu.png)

To describe where each data source comes from, see [Describe a data source](Institutions#describe-a-data-source).

### Delete an object

Click **Delete** at the bottom left. Ọkpan asks you to confirm: click **Confirm and delete** to go ahead, or **Cancel** to keep the object. This cannot be undone.

![Confirm the deletion of an object](images/objects-14-delete-object.png)

---

**Next step:** [Import data and mapping](Import-data-and-mapping)
