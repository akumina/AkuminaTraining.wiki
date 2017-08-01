# Thought Process

The Akumina framework ships and executes by default in 'Pre-Implementation' mode.   This means all page lifecycle steps of the framework make queries against the Sharepoint list.  This is done for easy configuration and quick setup.  This does provide some overhead that can be eliminated.  Most often times, when ready to go live, these lists are RARELY updated.  So we typically like to offload this data to the JS code itself.. Rather than query the list on every uncached page load.  For instance, one of the main lists for easy configuration which drives the entire framework is the 'DigispaceConfigurationIDS_AK' list.  This list contains configuration data.  This data should really NEVER change once launched...  so there is no need to keep it in the list.  It can be offloaded as configuration variables in Code.

We have taken the time to outline every list that gets queried in the page life cycle of the Akumina Framework.

# CDN