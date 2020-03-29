### [[Previous Step|Step 1]]

# Configure Project

### Update Global Variables (src/strings.ts)

```ts
/**
 * Global Constants
 */
export default {
    AppElementId: "project-app",
    GlobalVariable: "MyProject",
    ProjectName: "Project",
    ProjectDescription: "Created using the gd-sprest-bs library.",
    SolutionUrl: "/sites/dev/siteassets/sprest-bs-starter/index.html"
}
```

#### AppElementId

This property must match the element id defined in the ```assets/index.html``` file.

#### SolutionUrl

This property must match the location the ```assets/index.html, dist/[project name].js``` files are stored in SharePoint. This is the ```ContentLink``` property of the content editor webpart installed by this solution.

### [[Next Step|Step 3]]