# Import data and mapping

## What is importing?

Adding objects one by one takes time. When an institution can give you a list of its objects, for example an export from its collection database or online catalogue, you can **import** them all at once.

Importing happens in two parts:

- **Import data** brings in the information about the objects (their identifiers, descriptions, materials, dates…) from a file.
- **Import media** brings in the images and links each one to the right object.

Along the way you'll meet two ideas:

- **Data mapping**: every institution uses its own names for the columns in its files. One museum writes *Medium*, another *material_titles*. Mapping tells Ọkpan which column goes into which Ọkpan field, so that information from different institutions ends up in the same place. Once it's done, you can [search all institutions at once](Objects#search-across-institutions-with-mapped-fields).
- **Data source**: each file you import is recorded as a data source, so you always know where your information comes from. See [Data sources](Institutions#data-sources).

---

## Before you start

- **Add the institution first.** Every object belongs to an institution, so **Import data** stays greyed out until the project has at least one. See [Add an institution](Institutions#add-an-institution).
- **Have the file ready.** Ọkpan accepts **CSV**, **TSV**, **XLSX** (Excel), **JSON** and **XML** files. CSV is the most common: most museum databases and spreadsheet programs can export to it.
- **Images come separately.** The data file usually contains only the names of the image files. You import the images themselves afterwards, with [Import media](#import-media).

---

## Import data from an institution

Click **Import data** in the side menu, on the Objects page, or in an institution's **Objects** tab. Ọkpan guides you through five steps, shown at the top of the screen. Use **Next** to move forward, **Back** to return to the previous step, and **Cancel** to stop.

### 1. Add your data file

Click the box to choose a file, or drag and drop it there.

![Upload your data file](images/import-01-upload-file.png)

Ọkpan reads the file and tells you its format, its name and how many rows it has. Below, you see a **preview of the first rows**, so you can check it's the right file.

![The file is loaded](images/import-02-file-loaded.png)

#### JSON and XML files: show Ọkpan where the objects are

A CSV file is a simple table: one row per object. JSON and XML files are organised like a tree, with information grouped inside other information. For example, the list of objects may sit inside a group called *records*, and each object may contain smaller groups, such as its *dimensions* (height, width, depth) or a list of *images*.

When you load a JSON or XML file, Ọkpan shows its tree structure and asks you to **select where the objects are stored**. The screenshots below show a JSON file; XML files work the same way.

1. Look for the group that contains the list of objects. Ọkpan tells you how many items each group contains, for example **records – 5 items**.
2. Click the round button next to it. At the top, Ọkpan confirms how many objects it found, for example **Selected objects: 5**.

![Select where the objects are stored](images/import-02b-json-tree.png)

To check you chose the right group, click **⊕** to open it and look inside one object. You should see the information about a single object: its identifier, its titles, its materials, and so on. Click **⊖** to close it again.

![Looking inside one object](images/import-02c-json-object.png)

When you click **Next**, Ọkpan turns each object into a row of simple columns, so you can match them like those of a CSV file. Information that was grouped gets a column name that shows where it came from, for example *dimensions/height/value* or *titles/0/value*.

### 2. Describe the data source

Give the file a name and record where it comes from. This creates a [data source](Institutions#data-sources) for the institution.

![Describe the data source](images/import-03-data-source.png)

- **Name**: a name that helps you recognise the file.
- **Method**: how you obtained the data, for example *CSV file*.
- **Notes**: anything else worth knowing.
- **Institution** (required): the institution the objects belong to.
- **Date** (required): when the data was obtained.
- **Datasource Language**, **Copyright** and **Contact**: the language of the data, who owns the rights, and who provided it.

You can change these details later. See [Describe a data source](Institutions#describe-a-data-source).

### 3. Match your data

This is the **mapping** step: you tell Ọkpan which column of the file corresponds to which Ọkpan field.

#### Reuse a template

If you've already imported data from this institution, Ọkpan offers to reuse the mapping you saved last time (a **template**):

- **Reuse this template**: the columns are matched the same way as before. Check them and go on.
- **No, I want to create a new mapping**: start again.

![Reuse a template](images/import-04-reuse-template.png)

Templates are saved in the institution's [Data mapping](Institutions#data-mapping) tab.

#### Match each column

Ọkpan shows every column of the file, one after the other, and **suggests a match** for each. At the top you see how many fields are mapped, for example *87 out of 93 fields are mapped*.

![Match your columns to Ọkpan fields](images/import-05-match-columns.png)

For each column you see:

- its name, for example **object_id**
- a **Preview** of its values
- **Match to**: the Ọkpan field it goes into. The sparkle icon means Ọkpan suggested it.
- **Import Field**: untick it if you don't need this column at all. **Include All Fields** at the top ticks or unticks all columns.

Always check the suggestions. To change a match, click **Edit matched field**. Search for the Ọkpan field, tick it and click **Save changes**. Fields that Ọkpan thinks are likely are marked **Suggested**.

![Edit matched field](images/import-07-edit-matched-field.png)

If Ọkpan can't find a match, the column shows **This field is unmapped**. Click **Edit matched field** to choose one, or leave it unmapped if no Ọkpan field fits. As long as **Import Field** is ticked, an unmapped column is still imported: you'll find its values in the object's [Source data](Objects#source-data), but it won't go into any Ọkpan field.

![An unmapped field](images/import-06-unmapped-field.png)

> **Tip:** matching is flexible in both directions:
> - **Several columns can go into the same Ọkpan field.** For example, an institution's *english_designations*, *edo_designations* and *categories* columns can all be matched to **designation**.
> - **One column can go into several Ọkpan fields.** In **Edit matched field**, tick all the fields that apply.

### 4. Choose your object identifier

Choose the column that contains a **unique code for each object**, usually an accession or catalogue number.

![Choose the object identifier](images/import-08-object-identifier.png)

Ọkpan uses it to tell objects apart, and to **update existing objects safely** if you import a newer version of the same file in the future, instead of creating duplicates. This is the same **ID** you see ticked in the [Data mapping](Institutions#data-mapping) template.

### 5. Review and save

Check that everything looks right before importing. At the top you see:

- how many **objects** will be imported
- how many **fields** will be imported, and how many of them are **mapped**
- which column is the **object identifier**

![Ready to import](images/import-09-review.png)

Below, you can preview each object one by one with the arrows **‹ ›**: for each column you see the Ọkpan field it goes into and its value.

If something is wrong, click **Back** to fix it. When you're ready, click **Import** (for example *Import 7 objects*).

### After the import

- The new objects appear in the institution's **Objects** tab and on the Objects page, as **Drafts**. See [Draft and Completed](Objects#draft-and-completed).
- The file appears in the institution's **Data sources** tab, and the mapping is saved as a template in **Data mapping**.
- On each object page, [Source data](Objects#source-data) shows the original values and where each one was mapped.

### Import a newer version of the same file

If the institution sends you an updated file, import it again in the same way and choose the same **object identifier**.

Ọkpan recognises the objects that are already in the project, so it doesn't create duplicates. The new file is stored as a **separate data source**: each object keeps the information from the first file and gets the information from the new one, in a separate tab under [Source data](Objects#source-data). Nothing you changed by hand is lost, and you can compare the two versions.

See also [More than one data source](Objects#more-than-one-data-source).

---

## Import media

Once the objects are in Ọkpan, import their images. Click **Import media** in the side menu, or in an institution's **Media** tab. There are four steps.

### 1. Select institution

Choose the institution the images belong to.

### 2. Add your asset files

Click **Select files** to choose one or more images, or **Select directory** to choose a whole folder. Tick **Include subfolders** to also include the images in folders inside it. Ọkpan accepts the most common image formats, such as **.png**, **.jpg**, **.webp** and **.avif**.

![Select files to import](images/import-media-01-select-files.png)

The files appear in a list. Untick any you don't want to import.

### 3. Match your assets

Ọkpan now links each image to its object automatically, by comparing the **file name** with the objects' identifiers.

1. Under **Search in fields** you can choose other fields to look in as well, for example **images**, if the institution's file lists the image file names there. Leave it empty to search only the object identifiers.
2. Click **Start matching**.

![Link assets to objects](images/import-media-02-match.png)

Ọkpan shows how many images it linked, for example *6 out of 6 assets are linked*, and, for each image, the object it found.

- If a match is wrong, click **Edit linked asset**. Search for the right object, click **Add** next to it (Ọkpan marks likely objects as **Suggested**) and click **Confirm**.
- Click **×** to remove a link.

![Edit linked asset](images/import-media-03-edit-link.png)

Images that don't match any object are still imported. You can link them later. See [Link a media file to an object](Institutions#link-a-media-file-to-an-object).

### 4. Review and save

Ọkpan shows how many images will be imported and how many will be linked to objects, with the list of images and their objects.

![Review and save](images/import-media-04-review.png)

Click **Import** (for example *Import 6 assets*) to finish. The images appear in the institution's **Media** tab and on the pages of their objects.

---

**Next step:** [Connections](Connections)
