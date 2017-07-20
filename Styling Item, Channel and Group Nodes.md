The appearance of channel, channel group and item nodes can by styled in a variety of ways

# Hiding unwanted attributes

The nodes related to newsfeed carry a number of attributes to support conditional styles,
counting of new items, and feed management tasks. Not all of these attributes may relevant to users.
To hide the attributes you can use the Freeplane _Attribute Manager_ in the following way:

1. Open the _Attribute Manager_ in Freeplane.
2. De-select the attributes you do not want to see. Make sure the attributes you do want to see are selected.
   It is likely that you going to hide the attributes _ID_, _New_, and _Node Type_. This would
   look like so in the _Attribute Manager_
   
   ![Attribute Manager](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/AttributeManager.png)
4. Click _OK_
3. Execute action `View->Node attributes->Show selected attributes`
   
   This will change the appearance of attributes like so:
   
   ![Hidden Attributes](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/HiddenAttributes.png)
   
# Creating node specific, styles
 
In this chapter we are going to demonstrate how to generate conditional styles which change the appearance of
nodes in the news and channel hierarchy depending on the number or unread items.

For a tutorial on conditional styles watch _zipizap_'s [Conditional Styles](https://youtu.be/ayfifHlbyjc) video tutorial.
 
To support conditional styling
each node of the newschannel hierarch has a _Node Type_ attribute with one of the values: `RSSitem`, `RSSchannel`,
or `RSSchannelGroup`.
 
1. We are going to need 6 styles; 2 styles for each node type (news item, channel, channel group). The 2 styles
   for each node will be conditionally activated depending on the number of unread items. Use
   `Format->Manage Styles->Edit Styles` and create the 6 styles. For example you could create styles with
   following names:
   * For nodes of type `RSSItem`: _RSSitem_ and _RSSitemRead_
   * For nodes of type `RSSchannel`: _RSSchannel_ and _RSSchannelNoNews_
   * For nodes of type `RSSchannelGroup`: _RSSchannelGroup_ and _RSSchannelGroupNoNews_

2. Open the _Manage conditional styles for map_ dialog:
   `Format->Manage Styles->Manage conditional styles for map`
   
3. Create conditions and assign them to styles like so:

   ![Conditional styles](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/COnditionalStyles.png)