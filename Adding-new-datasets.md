# 1. At a glance
No all items on the list are required if some of the infrastructure already exists such as patientData related datasets, however all should be checked.

1. Add the new API models and services
    * `src/models/{yourApiModel}.ts`
    * `src/services/interfaces.ts`
    * `src/services/rest{Dataset}Service.ts`
    * Add any new services to the IOC container within `src/ioc`
        * Include an `identifer.ts` and initialise the service in `initialization.ts`
1. Add new type values
    * `EntryType` in `entryTypes.ts`
        * This require the full details model to be added.
    * `commentEntryType.ts` - if comments are available for this entry type.
    * `dataSource.ts` - if the dataset can be blocked
    * `errorType.ts` - for reporting errors
1. Add new Pinia store or extend functions and refs to an existing store.
1. Add the `TimelineEntry` inherited class.
1. Add Timeline component which consumes the newly created timeline entry.
    * Register the component in `plugins/components.ts`
1. Extend Timeline Component to retrieve data.
1. Add Filter record count code in `getFilterCount` method.
1. Add the `EntryType` or tile definition to the `LandingView.vue` component if required.


# 2. Breakdown
## 2.1 Communicating with the API

In the `/src/services/` folder, extend `interfaces.ts` file with the new API details, whether its a full new API interface or just endpoints it should be added here. Add or update the `rest{feature}Service.ts` file required for this new dataset.
Any supporting models should be under the `models` folder.

Some things to remember is to check if the feature is enabled through the `featuretoggleconfig.json` retrieved with the configuration endpoint call on startup.

## 2.2 Pinia store
Add a pinia store definition to `src/stores`
Follow the last implementation for the latest standards in implementing and managing the management of loading flags.

## 2.3 Types
The `entryType.ts` and its accompanying details map will expose data to the many recurring components/features within the application. This includes the quick links, and the landing page sections. The details here include the description which is used on the landing page and the quick link text. An important aspect here is to add the name of the upcoming timeline for the `component` property. This is used to tell Vue what component should be rendered for a particular timeline entry.

If the dataset allows for notes, then `commentEntryTypes.ts` needs to be extended to include the new code that will be used to store the comment with the correct relationship in the database, this value can be found within the database's `CommentEntryTypeCode` table. This should have already been added with the backend work related to this dataset.

The `dataSource.ts` should be correctly extended with the datasource value used by the admin/API to block access to the data, forgetting this setup with result in calls being made against the API which result in an empty response, adding it here allows one to check if the dataset is blocked before calling.

## 2.4 Timeline
### 2.4.1 TimelineEntry
Dataset data is transformed from the API data models to a model that inherits from the TimelineEntry class. This class houses some basic filter testing code for the `TimelineComponent`'s functioning.

Thus, taking the API data model that was added under the `models` folder from section 2.1 one creates a dataset specific `{dataset}TimelineEntry` class within `models/timeline`. This class will house the constructor which sets the `EntryType` for the entry instance, it will also become the wrapping class to abstract the underlying data from the API model.

This new `{dataset}TimelineEntry` class will be responsible for exposing the underlying data to the upcoming timeline component.

### 2.4.2 Timeline Entry Component
This component is the component that is repeated in the timeline and is the crux of this endeavour to display and allow users to interact with the returned data.

Following the latest entry to be added as a guide for the latest standards. Each component's requirements are dictated by the product owner and the UX designer the requirements cannot be defined here.

You will need to register this new Timeline Entry Component under `/src/plugins/components.ts`. To ensure that the string name of the component registered under the `entryTypeMap.get(EntryType.{yourDatasetType}).component` will be recognised as a component to be rendered. (If you don't see your component rendering but nothing seems to be breaking, this is likely your problem).

### 2.4.3 TimelineComponent
The TimelineComponent is the hub for all the datasets and handles retrieval and filtering entries before being displayed to the user. You will need extend the `fetchDataset` method or register a new `patientDataTypes` value. The timeline component is also responsible for determining if data is also still being retrieved and the conditions under `datasetIsLoading` should be extended for this purpose.

In theory on a basic dataset extension this should be all the changes necessary to get the data to the timeline.

## 2.5 Landing View
The landing view is often used to tell users what we offer, so adding the EntryType to the services or the datasets `EntryType` collections and with the help of the details stored in the `entryTypeMap` will help manage the display of all the required parts.