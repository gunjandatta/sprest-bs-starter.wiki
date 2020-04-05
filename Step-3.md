### [[Previous Step|Step 2]]

# Configure Project

### Update Global Variables (src/strings.ts)

```ts
/**
 * Global Constants
 */
export default {
    AppElementId: "project-app", // The element id in assets/index.html
    GlobalVariable: "MyProject", // Referenced by src/index.ts to set the global variable
    ProjectName: "Project", // Referenced as needed
    ProjectDescription: "Created using the gd-sprest-bs library.", // Referenced as needed
    SolutionUrl: "/sites/dev/siteassets/sprest-bs-starter/index.html" // Referenced by the src/cfg.ts to set the content editor webpart link url
}
```

#### AppElementId

This property must match the element id defined in the ```assets/index.html``` file.

#### SolutionUrl

This property must match the location the ```assets/index.html, dist/[project name].js``` files are stored in SharePoint. This is the ```ContentLink``` property of the content editor webpart installed by this solution.

### [[Next Step|Step 4]]