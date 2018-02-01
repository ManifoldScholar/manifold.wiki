## Why do we need this feature?

Projects hosted on Manifold are currently listed in alphabetical order based on the sort title. This naive sorting mechanism does not provide publishers with the tools they need to promote specific projects in the library. Publishers need control over the order of projects within a list.

## User Stories

* As an admin...
  * I see a "manage project library" button on my backend dashboard
  * I can click the "manage project library" button and be taken to the "manage project library" view
  * Using the "manage project library" view...
    * I see a searchable, paginated list of available projects
    * I see a list of projects labelled "Promoted Projects"
    * I can drag an available project into the promoted projects list
    * I can remove a project from the promoted projects list
    * I can re-sort projects within the promoted projects list
* As a reader...
  * I see the promoted projects first, in the specified order
  * I see non-promoted projects listed after the promoted projects, sorted by last_updated timestamp

## Design Notes

TBD

## Development Notes

TBD