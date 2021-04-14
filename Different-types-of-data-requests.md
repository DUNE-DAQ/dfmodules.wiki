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