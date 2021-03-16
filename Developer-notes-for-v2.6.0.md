16-Mar-2021, KAB: Some notes on Dataflow topics for v2.6.0

Questions to ask:
1. Will we need to read fragment-like data out of the Trigger App to store it in the TriggerRecords?  Better said, will we need to store the Timing TPs that happened around the time of the trigger in the TriggerRecord?
1. Is it OK to stick with a single DataWriter for v2.6.0.  (I presume Yes.)
1. How many different types of DataSelection modules should we attempt to include?  Clearly, we would want something that has equivalent functionality to the existing TriggerDecisionEmulator, and that is probably a simple Module-Level Trigger.  We may not *need* much more than that, but we may *want* more than that, as a proof of concept and to get a head-start on features that will be needed later.
1. How will we geographically identify DAPHNE readout units?  APA# and Link#, or something different?  If APA# and Link#, will we want a detector-type field in GeoID?

Things that I suspect that we will need to take care of and should probably start talking about soon:
1. Work together with Software Coordination and Offline folks to make the _dataformats_ package available to both online and offline.

To-do:
1. Sketch out the modules that we want to use inside the DF App.
1. Provide serialization for DataRequests and Fragments.
1. Provide sample HDF5 file from a MiniDAQ test to Offline folks.
1. Discuss whether we can/should provide system configuration information in raw-data-file-metadata information that we provide to offline.

Some possible forward-looking ideas (to be discussed before we start any work on these):
1. Investigate long-window readout as a hook to start thinking about storing data in TimeSlices instead of TriggerRecords?
1. Investigate distributed event building?

Cleanup tasks
1. Make use of generated configuration objects in unit tests.
