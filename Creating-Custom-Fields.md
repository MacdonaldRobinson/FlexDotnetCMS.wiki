- In order to create custom fields you will need to click on the "Fields" Tab
- Field Code: This is a string with no spaces, this is what will be used to pull the value of this field into the "Layouts" Tab
- Field Label: This is the label for the field, which will show up in the "Main" Tab
- Render Label After Control: If checked the Field Label will be rendered after the control, instead of before it.
- Group Name: This is optional, this is used to group fields together in the "Main" Tab, A new group will create a new accordion menu containing the fields that are grouped under it.
- Select a Type: This is a drop down list of predefined Field Types, changing this will change all the fields below it.
- Front End Layout: This is what determines how the field will render in the front end, you have the ability to put Razor Code in here, so you can actually use foreach loops if conditions etc.

![FieldsTab](http://macdonaldrobinson.github.io/FlexDotnetCMS/images/FieldsTab.jpg)

- Once you have added a field, you will need to click on the node for the current page in the site tree again.
- This will reload the page and if you scroll down you will see your newly added field

![CustomFieldsInMainTab](http://macdonaldrobinson.github.io/FlexDotnetCMS/images/CustomFieldsInMainTab.jpg)

- You can now enter content into the new field and hit the "Save" button, this will save the contents of the field.
- In order to pull this field into the front end, you will need to go to the "Layouts" Tab
- In the "Main Layout" editor, you can pull in this field by entering the short code: {Field:FieldCode} where FieldCode is replaced with what the actual field code is for the newly added field
- If you start typing Field.. you should get code completion and see all the FieldCode's you can use
- Once you are done click the "Save" button, the page should refresh and you should be able to see the new field value in the browser panel.
- You can always go back to the "Fields" Tab and edit, delete, reorder and create new fields
- The best way to see what each field does is by creating new fields of different types and grouping some fields together by giving them the same Group Name and see how they work.

[Next Step](Quick-Editing-from-the-front-end)