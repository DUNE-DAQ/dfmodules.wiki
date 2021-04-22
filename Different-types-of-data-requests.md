21-Apr-2021, KAB

A possibly extreme way to handle different types of detectors/readout/components in GeoID is to make the granularity dynamic.  This could address the desire to make a change now that may reduce the probability of needing to make more changes later.  It could also dodge the need to pick granularity names that are generic enough to handle very different types of detectors/readout.

GeoID:
* _component type_ or _readout type_ (probably not _detector type_)
   * enum(?) with values for TPC, PDS, DataSelection, etc.
* [short] number of levels of granularity contained in this ID
* [array of short] component identifiers at the different levels of granularity

For the HD TPC, component_id[0] would contain the APA number, component_id[1] would contain the FELIX Link number, component_id[2] could contain the WIB number, component_id[3] could contain the FEMB number.

For the HD DataSelection system, component_id[0] could contain special values for TPs, TAs, or TCs.  Or, maybe the component type would be used to differentiate those, and the component_id list could use the same values as the TPC or PDS.

_For the translation of ComponentRequests to Readout entity in the RequestGenerator, the map could contain the minimal amount of granularity that is needed_.  For example, if DataLinkHandler #9238 is handling the readout of the TPC for APA 67, Link 2, then any ComponentRequest that has [ComponentType == TPC, component_id[0] == 67, component_id[1] == 2] would get sent to that DLH, independent of whether component_ids 2 or greater are specified in the request.

_For the mapping of ComponentRequst/GeoID to HDF5 Groups and DataSets, I think that we will want a somewhat static mapping of component identifier levels to names, based on Component Type_.  So, for the HD TPC,
* the value in component_id[0] would get appended to string "APA" and the resulting string would become the name of an HDF5 Group
* the value in component_id[0] would get appended to string "Link" and the resulting string would become the name of an HDF5 Group/DataSet
* etc.

We will have to learn the right names to use for other types of detectors.

Back to the DataSelection readout, a question:  What would we want the Group/DataSet names to look like for TAs and TCs?
* TriggerRecord00005/
   * TriggerCandidates/
      * TC001
   * TPC/
      * APA0001/
         * Link01
   * TriggerRecordHeader


***

14-Apr-2021, KAB

This page is intended to capture information about different types of data requests.  (Another way to say this is "how will we need to evolve the v2.4.0 concept of GeoID in Component Lists to handle DataSelection, Vertical Drift, Near Detector, etc. data.)

Use cases:
1. horizontal drift TPC data
1. HD photon data
1. HD DataSelection data
1. vertical drift data (TPC?  Photon?)
1. near detector data (presumably SAND, etc.)

***

Currently, the TriggerDecision message that is used in the MiniDAQ contains a vector of ComponentRequests, where each ComponentRequest has an instance of the GeoID class along with readout window begin and end times.  The GeoID class contains an APA number and a Link number.

This existing GeoID class is clearly focused on horizontal drift TPC data (the HD detector is APA-based).

We should think about and discuss how to evolve this model to handle the different types of detectors and readout listed above.