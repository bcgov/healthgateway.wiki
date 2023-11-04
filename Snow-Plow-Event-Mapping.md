## Introduction

The new payload definitions for Snow Plow calls are documented below, and the linked pages provide exact mappings between old events and the new events so the data can be converted.

## New Payload Definitions

### Health Gateway Payloads

<table>
  <thead>
    <tr>
      <th>action</th>
      <th>text</th>
      <th>Additional Properties</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>"Download"</td>
      <td>"Document"</td>
      <td>dataset | type<sup>optional</sup> | format | actor</td>
    </tr>
    <tr>
      <td>"Download"</td>
      <td>"Document"</td>
      <td>type | format | actor</td>
    </tr>
    <tr>
      <td>"Download"</td>
      <td>"Export"</td>
      <td>dataset | format | actor</td>
    </tr>
    <tr>
      <td>"Load"</td>
      <td>"Data"</td>
      <td>dataset</td>
    </tr>
    <tr>
      <td>"Submit"</td>
      <td>"Rating"</td>
      <td>rating</td>
    </tr>
    <tr>
      <td>"Submit"</td>
      <td>"Request"</td>
      <td>type</td>
    </tr>
    <tr>
      <td>"View"</td>
      <td>"Page"</td>
      <td>url</td>
    </tr>
    <tr>
      <td>"Visit"</td>
      <td>"External Link"</td>
      <td>destination | origin</td>
    </tr>
    <tr>
      <td>"Visit"</td>
      <td>"Internal Link"</td>
      <td>destination | origin</td>
    </tr>
  </tbody>
</table>

### Health Gateway Admin Payloads

<table>
  <thead>
    <tr>
      <th>action</td>
      <td>text</th>
      <th>Additional Properties</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>"Mail"</td>
      <td>"Document"</td>
      <td>type</td>
    </tr>
    <tr>
      <td>"Print"</td>
      <td>"Document"</td>
      <td>type</td>
    </tr>
  </tbody>
</table>

## Specific Mappings

1. [Covid19 View](Covid19-View)

1. [Legacy Dependent Card](Legacy-Dependent-Card)

1. [Dependent Dashboard Tab](Dependent-Dashboard-Tab)

1. [Home View](Home-View)

1. [Organ Donor Details Card](OrganDonor--Details-Card)

1. [BC Cancer Screening Timeline](BC-Cancer-Screening-Timeline)

1. [Clinical Document Timeline](Clinical-Document-Timeline)

1. [Covid 19 Test Result Timeline](Covid-19-Test-Result-Timeline)

1. [Diagnostic Imaging Timeline](Diagnostic-Imaging-Timeline)

1. [Lab Result Timeline](Lab-Result-Timeline)

1. [Vaccine Card View](Vaccine-Card-View)

1. [Rating](Rating)

1. [Immunization Document](Immunization-Document)

1. [Recommendation Dialog](Recommendation-Dialog)

1. [Export Reports](Export-Reports)

1. [Clinical Document Store](Clinical-Document-Store)

1. [Health Visit Store](Health-Visit-Store)

1. [HospitalVisit Store](Hospital-Visit-Store)

1. [Immunization Store](Immunization-Store)

1. [Lab Result Store](Lab-Result-Store)

1. [Medication Store](Medication-Store)

1. [Note Store](Note-Store)

1. [Patient Data Store](Patient-Data-Store)

1. [Special Authority Request Store](Special-Authority-Request-Store)

1. [Admin Covid Card](Admin-Covid-Card)

## Datasets

References to "\<dataset\>" in the mappings correspond to the following entries. The values are changing to be more presentable.

| Current Value | New Value |
| --- | --- |
| bc_cancer_screening | BC Cancer |
| document | Clinical Documents |
| covid_test | COVID-19 Tests |
| health_visits | Health Visits |
| hospital_visits | Hospital Visits |
| diagnostic_imaging | Imaging Reports |
| immunizations | Immunizations |
| lab_results | Lab Results |
| my_notes | Notes |
| medications | Medications |
| special_authority | Special Authority Requests |