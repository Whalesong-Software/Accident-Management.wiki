# Tech Stack:
- TypeScript
- Gastby
- Express
- Mongo
- Docker

# User Interface:
Upon login, the user will be presented a dashboard with accident statistics and a table/list of open accidents (there will also be a switch to show all accidents). The table rows will be clickable and will link to the accident's page, and there will be a green FAB in the bottom right that pops up a modal to create a new accident.

# Cost Tracking:
We will need a way to track accident costs. The data each line item should hold: Type/Name, amount, documents (?). We don't want to hard code each fee/cost type in a drop down, but we also want the type names to be somewhat consistent. The drop down for selecting the type/name will be a combobox that will allow the user to type whatever name they want, but will also display in the drop down all past used names that filter as the user types. There will also be a separate tool to consolidate the names in case there is some inconsistency.
