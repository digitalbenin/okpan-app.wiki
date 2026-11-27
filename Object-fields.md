# Object fields

## What are object fields?

**Object fields** are the pieces of information each object in your project can have: its description, materials, dimensions, the date it was made, and so on.

Ọkpan has two kinds:

- **[Mapping fields](#mapping-fields)**: the shared fields that come with Ọkpan. When you import data, you match the institutions' columns to these fields, so that information from different institutions ends up in the same place.
- **[Custom fields](#custom-fields)**: extra text fields you create yourself, for information that your project needs and that the institutions' data doesn't include.

Find both in the side menu, under *Settings* → **Object fields**.

For both kinds, you decide whether each field is **visible on the website** you publish.

---

## Mapping fields

**Mapping fields** are the list of fields you can use to [map the data](Import-data-and-mapping#3-match-your-data) you receive from institutions.

![Mapping fields](images/fields-01-mapping-fields.png)

### Why they matter

Each institution labels its information in its own way. For example, Ọkpan has a **display status** field. One institution exports this information as *On display*, another calls it *Status*. When you import their data, you match both to **display status**. From then on, all objects share the same field, whatever each institution called it.

This is what lets you [search all institutions at once](Objects#search-across-institutions-with-mapped-fields).

### The list of fields

The fields are grouped by theme, for example **Institution Context**. For each field you see:

- its **Field name**, for example **accession date**
- a **Description** of what it contains, for example *Date the artifact was added to the collection*
- **Visibility on website**: tick it to show this field on the website, untick it to keep it private

Use **Search** to find a field quickly.

<!-- TO CHECK: do changes to Visibility on website need saving? What are the other groups besides Institution Context? -->

---

## Custom fields

**Custom fields** let you record information that goes beyond the institutions' data and your connections, for example your own research notes.

![Custom fields](images/fields-02-custom-fields.png)

> **Example:** Ọkpan already has a **display status** mapping field, to record whether an object is on display or in storage. But your project also needs to record the date each object was first displayed. You add a custom field called *Date on display*.

Custom fields are the same for every object in the project. You fill them in on each object page, under [Custom fields](Objects#custom-fields).

### Add a custom field

Click **Add field**, write the field's name and, if you like, a description, then save.

<!-- TO CHECK: screenshot and steps of the Add field form (name, description, visibility, languages?) -->

### Manage custom fields

The list shows each field's **Field name**, its **Description** and whether it is **visible on the website**. Under **Actions**:

- click the **pencil** to edit the field
- click the red **–** to delete it

<!-- TO CHECK: when a custom field is deleted, is the information already written in it deleted from all objects? Is there a confirmation? -->

By default, custom fields are not shown on the website. Tick **Visibility on website** to publish one.

<!-- TO CHECK: confirm custom fields are hidden by default (Notes is unticked in the screenshot) -->

---

**Next step:** [Project settings](Project-settings)
