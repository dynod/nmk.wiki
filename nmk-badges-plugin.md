This page list the contributed items by the **`nmk-badges`** plugin.

# Config

Here are the configuration items defined by the **`nmk-badges`** plugin.

| **Name**             | **Type**  | **Default value** | **Usage** |
| --------             | --------  | ----------------- | --------- |
| badgesTarget         | str       | "${PROJECTDIR}/README.md" | Target markdown file for badges generation |
| badgesStamp          | str       | "${outputDir}/.badges"            | Badges generation stamp file |
| badgesBeginPattern   | str       | "\<!-- NMK-BADGES-BEGIN -->" | Begin pattern for badges insertion in markdown file |
| badgesEndPattern     | str       | "\<!-- NMK-BADGES-END -->"   | End pattern for badges insertion in markdown file |
| badges               | List[Dict]| {} | List of badges to be generated. Each item in this list is expected to be an object with the following keys:<br />- *alt*: Alternative text for the badge image<br />- *img*: Badge image URL<br />- *url*: Badge target link URL<br />- *if*: Generate this badge only if condition is met<br />- *unless*: Generate this badge unless condition is met<br /><br />Badges conditions are handled the same way than tasks ones. |


***
# Tasks

## Setup tasks

All the following tasks are declared as **`setup`** task dependencies.

### badges

This task is used to generate in **`badgesTarget`** markdown file the badges listed in the **`badges`** variable.
