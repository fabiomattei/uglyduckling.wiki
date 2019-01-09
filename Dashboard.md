If you think about it, a dashboard is just a container that allows you to put blocks of information in a page.

A dashboard Resource basically contains just the data to allow the user to arrange [[resources|Resource]] in a page. UD leverages the Bootstrap Grid model so what you need to do is just to point the right [[resource|Resource]], set the *row* number and the *width* of the block (in bootstrap terms) and to give a *title* to the panel.

You do that writing a block like this:

```
#!json
{ "title":"New request", "resource":"newformrequestv1", "row":"2", "width":"4" }
```

This allows you to put a block in a dashboard grid.

A complete example of a dashboard is the following:

```
#!json
{ 
  "name": "managermaindashboard",
  "metadata": { "type":"dashboard", "version": "1" },
  "allowedgroups": [ "administrationgroup", "teachergroup", "managergroup" ],
  "title":"Manager dashboard",
  "panels":[
    { "title":"My chart", "resource":"requestchartv1", "row":"1", "width":"6" },
    { "title":"My table", "resource":"smallrequesttablev1", "row":"1", "width":"6" },
    { "title":"Last request inserted", "resource":"lastinforequestv1", "row":"2", "width":"6" },
    { "title":"New request", "resource":"newformrequestv1", "row":"2", "width":"4" },
    { "title":"Search a report", "resource":"searchreportv1", "row":"2", "width":"4" },
    { "title":"Export a report", "resource":"requestexportv1", "row":"2", "width":"4" }
  ]
}
```

A part the usual [[resource header|Resource-header]] at the top you can see we put 6 *panels* in a dashboard using the schema just explained.
