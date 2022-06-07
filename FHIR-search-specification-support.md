

# FHIR search specification

This document tracks the support for the FHIR search specification supported by the SDK (fhirEngine library) and common example use cases for the wiki. It will be updated over time. 


## Search parameter types

The following table summarizes the support (released and planned) for search parameter types within the SDK  - https://www.hl7.org/fhir/search.html


<table>
  <tr>
   <td>
   </td>
   <td>Support
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>String
   </td>
   <td>Yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Number
   </td>
   <td>Yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Date
   </td>
   <td>Yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>DateTime
   </td>
   <td>Yes
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Token
   </td>
   <td>Partial
   </td>
   <td>URI, code, boolean
   </td>
  </tr>
  <tr>
   <td><a href="https://www.hl7.org/fhir/search.html#reference">Reference</a>
   </td>
   <td>Yes
   </td>
   <td>See examples
   </td>
  </tr>
  <tr>
   <td>Quantity
   </td>
   <td>No
   </td>
   <td>Planned
   </td>
  </tr>
  <tr>
   <td>Special
   </td>
   <td>In-progress
   </td>
   <td>TBC
   </td>
  </tr>
  <tr>
   <td><a href="https://www.hl7.org/fhir/search.html#composite">Composite</a>
   </td>
   <td>Yes
   </td>
   <td>AND and OR are supported
   </td>
  </tr>
</table>



## Search prefixes

https://www.hl7.org/fhir/search.html#prefix


<table>
  <tr>
   <td>
   </td>
   <td>Support
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>eq
   </td>
   <td>Partial
   </td>
   <td>Numerical and date values
   </td>
  </tr>
  <tr>
   <td>ne
   </td>
   <td>Partial
   </td>
   <td>Numerical and date values
   </td>
  </tr>
  <tr>
   <td>gt
   </td>
   <td>Partial
   </td>
   <td>Numerical and date values
   </td>
  </tr>
  <tr>
   <td>lt
   </td>
   <td>Partial
   </td>
   <td>Numerical and date values
   </td>
  </tr>
  <tr>
   <td>ge
   </td>
   <td>Partial
   </td>
   <td>Numerical and date values
   </td>
  </tr>
  <tr>
   <td>le
   </td>
   <td>Partial
   </td>
   <td>Numerical and date values
   </td>
  </tr>
  <tr>
   <td>sa
   </td>
   <td>No
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>eb
   </td>
   <td>No
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ap
   </td>
   <td>No
   </td>
   <td>
   </td>
  </tr>
</table>



## Modifiers

https://www.hl7.org/fhir/search.html#modifiers


<table>
  <tr>
   <td>
   </td>
   <td>Support
   </td>
   <td>Notes
   </td>
  </tr>
  <tr>
   <td>:contains
   </td>
   <td>Partial
   </td>
   <td>String
   </td>
  </tr>
  <tr>
   <td>:exact
   </td>
   <td>Partial
   </td>
   <td>String
   </td>
  </tr>
  <tr>
   <td>:missing, :text, :in, :below, :above, :not-in
   </td>
   <td>No
   </td>
   <td>
   </td>
  </tr>
</table>


Other:



*   Search by meta-data - in-progress: https://github.com/google/android-fhir/issues/481