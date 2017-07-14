A _news channel_ can be created as a child of any node, eccept other _news channels_ or _news items_.

To create a new channel follow steps:

1. Select any parent node for the new channel. Please note that the selected node should not be
   another channel or news item. 
   See also [[Organizing News Channels]] to organize channels in a
   conventient way
   
2. Execute the action `Tools->RSS News->New Channel`. THis generates a new, unconfigured news channel node:

   ![New Channel](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/NewChannel.png)
   
   The new channel is pre-selected.
   
3. To configure a channel for the new node:
   1. Get a RSS news channel url.
   
      Often blogs or sites have a _news_ icon to indicate that a news feed is available.
      
      ![RSS](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/Feed24.png)
      
      Sometimes the term _RSS_ is mentioned somewhere on the page.
       
      To search for news channels you can use a specialized search service such as [Ukora RSS search](https://www.rsssearchhub.com)
      
      For example to find a Java related news channel you would enter the term _Java_ in the search box and hit enter.
      Let's say we would like to subscribe to the _DZone_ feed we see in the search result:
       
      ![Java Search](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/JavaSearch.png)
      
      To get the _DZone_ feed url we click on the _DZone_ in the search result:
      
      ![DZone](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/DZone.png)

      This gives us a preview of the feed content as well as the channel url, which we can select with
      the mouse and copy to the clipboard.
      
   2. Right-mouse click to open the new channel node's context menu
      and execute the `Link->Add or modify hyperlink (type)` dialog or press the _CTRL-K_ shortcut.
      This opens the url input box. If the channel is configured the first time the url from the clipboard
      should alread be inserted. Just press _OK_ to configure the channel's feed url.
      
   3. Specify the number of items to download for the channel. By default 10 news items are downloaded:
   
      ![Item Limit](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/ItemLimit.png)
      
   4. Update the channel. Execute `Tools->RSS News->Update Newsfeeds`or hit the _F5_ shortcut key.
      This downloads the newest items up to the specified limit:
      
      ![Items](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/Items.png)
      
      Execute the _Update Newsfeeds_ again whenever you want to check a feed for new items.
      
      **Note**: On first update the node' core text is automatically changed to the channel's title.
      
      To read the mews content of an news item, click on the node's link or open the note window:
      
      ![Item content](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/ItemsDetails.png)