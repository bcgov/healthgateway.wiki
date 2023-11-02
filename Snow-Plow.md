<table>
  <thead>
    <tr>
      <th>Action/Text</th>
      <th colspan="4">Properties</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Download/Document</td>
      <td colspan="4">Dataset | Type | Format | Actor</td>
    </tr>
    <tr>
      <td>Download/Document</td>
      <td>Dataset | Format | Actor</td>
    </tr>
    <tr>
      <td>Download/Export</td>
      <td>Dataset | Type | Format</td>
    </tr>
    <tr>
      <td>Download/COVID</td>
      <td>Type | Format</td>
    </tr>
    <tr>
      <td>Load/Data</td>
      <td>Dataset</td>
    </tr>
    <tr>
      <td>Request/COVID</td>
      <td>Type</td>
    </tr>
    <tr>
      <td>Submit/App Rating</td>
      <td>Rating</td>
    </tr>
    <tr>
      <td>View/COVID</td>
      <td>Page</td>
    </tr>
    <tr>
      <td>Visit/External Link</td>
      <td>Location</td>
    </tr>
    <tr>
      <td>Visit/Internal Link</td>
      <td>Location | Actor</td>
    </tr>
    <tr>
      <td>Admin/COVID</td>
      <td>Request</td>
    </tr>
  </tbody>
</table>

**1. [Covid19 View](Covid19-View)**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Page</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>view_card</td>
      <td>COVID Card</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>View</td>
      <td>COVID</td>
      <td>COVID Card</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_card</td>
      <td>COVID Card Image</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Proof</td>
      <td>Image | PDF</td>
      <td>User</td>
    </tr>
</table>

**2. Legacy Dependent Card**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>Click Button</td>
      <td>Dependent Proof</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>Current</td>
      <td>Download Card</td>
      <td>Dependent Proof</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Proof</td>
      <td>PDF</td>
      <td>Dependent</td>
    </tr>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_report</td>
      <td>Dependent Lab PDF</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>Lab</td>
      <td>PDF</td>
      <td>Dependent</td>
    </tr>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_report</td>
      <td>Dependent Clinical Doc</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>Clinical</td>
      <td>PDF</td>
      <td>Dependent</td>
    </tr>
</table>

**3. Dependent Dashboard Tab**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Location</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>dependent_all_records</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>Timeline</td>
      <td>Dependent</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Location</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>dependent_recommendations</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>Imms Recommendation</td>
      <td>Dependent</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click_button</td>
      <td>Dependent Proof</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Proof</td>
      <td>PDF</td>
      <td>Dependent</td>
    </tr>
</table>

**3. Home View**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>home_federal_proof</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Proof</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click_button</td>
      <td>FederalPVC</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Proof</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>home_all_records</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>Timeline</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>home_bc_vaccine_card</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>BC Vaccine Card</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Actor</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>home_organ_donor_registration</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>User</td>
      <td>Organ Donor Registration</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Actor</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>home_recommendations</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>User</td>
      <td>Imms Recommendation</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Actor</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>home_primarycare</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>External Link</td>
      <td>User</td>
      <td>Primary Care</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Actor</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>home_&lt;quick link dataset&gt;</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>User</td>
      <td>Quick link [&lt;quick link dataset&gt;]</td>
    </tr>
  </tbody>
</table>

**4. Organ Donor Details Card**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_Document</td>
      <td>Organ Donor</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>Organ Donor</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>

**5. BC Cancer Screening Timeline**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Type</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_Document</td>
      <td>BC Cancer Screening PDF | BC Cancer Result PDF</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>BC Cancer</td>
      <td>Recall | Result</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>

**6. Clinical Document Timeline**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_Document</td>
      <td>Clinical Document PDF</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>Clinical</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>

**7. Covid 19 Test Result Timeline**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_Document</td>
      <td>COVID Test PDF</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Test</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>

**8. Diagnostic Imaging Timeline**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_Document</td>
      <td>Diagnostic Imaging PDF</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>Imaging Document</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>

**9. Lab Result Timeline**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_Document</td>
      <td>Laboratory Document PDF</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>Lab</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>

**10. Vaccine Card View**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Actor</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>view_qr</td>
      <td>vaxcard</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>Internal Link</td>
      <td>User</td>
      <td>Vaccine Card Public</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>save_qr</td>
      <td>vaxcard</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Proof Public</td>
      <td>Image</td>
      <td>User</td>
    </tr>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_card</td>
      <td>Public COVID Card PDF</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>COVID Proof Public</td>
      <td>PDF</td>
      <td>User</td>
    </tr>
</table>

**11. Rating**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Rating</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>submit_app_rating</td>
      <td>app_rating_skip | app_rating_&lt;1 | 2 | 3 | 4 | 5&gt;</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Submit</td>
      <td>App Rating</td>
      <td>skip | 1 | 2 | 3 | 4 | 5</td>
    </tr>
  </tbody>
</table>

**12. Immunization Document**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>public_health_page</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>External Link</td>
      <td>Public Health Immunization Schedule</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>bc_gov_imms</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>External Link</td>
      <td>BC Gov Immunization</td>
    </tr>
  </tbody>
</table>

**13. Recommendation Dialog**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_report</td>
      <td>Immunization (PDF) | Dependent_Immunization (PDF)</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>Immunization</td>
      <td>PDF</td>
      <td>User | Dependent</td>
    </tr>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Actor</th>
      <th>Location</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click</td>
      <td>bookvaccine</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Visit</td>
      <td>External Link</td>
      <td>Book a Vaccine</td>
    </tr>
  </tbody>
</table>

**14. Export Reports**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action</th>
      <th>Text</th>
      <th>Dataset</th>
      <th>Format</th>
      <th>Actor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>download_report</td>
      <td>&lt;dataset&gt; (CSV | PDF | XLSX) | Dependent_&lt;dataset&gt; (CSV | PDF | XLSX)</td>
      <td>n/a</td>
      <td>n/a</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Download</td>
      <td>Document</td>
      <td>&lt;dataset&gt;</td>
      <td>CSV | PDF | XLSX</td>
      <td>User | Dependent</td>
    </tr>
</table>

**15. Clinical Document Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>ClinicalDocument</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>ClinicalDocument</td>
    </tr>
  </tbody>
</table>

**16. Health Visit Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>HealthVisit</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>HealthVisit</td>
    </tr>
  </tbody>
</table>

**17. HospitalVisit Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>HospitalVisit</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>HospitalVisit</td>
    </tr>
  </tbody>
</table>

**18. Immunization Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>Immunization</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>Immunization</td>
    </tr>
  </tbody>
</table>

**19. LabResult Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>LabResult</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>LabResult</td>
    </tr>
  </tbody>
</table>

**20. Medication Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>Medication</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>Medication</td>
    </tr>
  </tbody>
</table>

**21. Note Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>Note</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>Note</td>
    </tr>
  </tbody>
</table>

**22. Patient Data Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>DiagnosticImaging | BcCancerScreening</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>DiagnosticImaging | BcCancerScreening</td>
    </tr>
  </tbody>
</table>

**23. Special Authority Request Store**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Dataset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>load_data</td>
      <td>SpecialAuthorityRequest</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Load</td>
      <td>Data</td>
      <td>SpecialAuthorityRequest</td>
    </tr>
  </tbody>
</table>

**24. Admin Covid Card**

<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Request</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click_button</td>
      <td>mail_proof</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Admin</td>
      <td>COVID</td>
      <td>Mail</td>
    </tr>
  </tbody>
</table>
<table>
  <thead>
    <tr>
      <th></th>
      <th>Action/Text</th>
      <th>Text</th>
      <th>Request</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Current</td>
      <td>click_button</td>
      <td>print_proof</td>
      <td>n/a</td>
    </tr>
    <tr>
      <td>New</td>
      <td>Admin</td>
      <td>COVID</td>
      <td>Print</td>
    </tr>
  </tbody>
</table>
