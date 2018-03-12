The Youtube user [PPC Mode](https://www.youtube.com/channel/UC6DuyxNTs79lhZsUoMmYCiQ) sent us these questions about 10 days ago and we were happy to answer all the questions and agreed to publish them here on our wiki.

### Q: How can you best describe to someone who may not know, the purpose of PT Magic and who it’s for?  
A: The purpose of PT Magic is to provide an addon for Profit Trailer that enables a user to configure adjustments to your Profit Trailer bot trading settings based on different market conditions.  
To do that, PT Magic collects market data that's available through the public API of the user's exchange and/or CoinMarketCap.com and builds trends that the users may freely setup as they need them to be. This includes setting different timeframes, different numbers of markets and if a user wants to see the trend against his main market (for example BTC) or the appropriate USD value.  
One key aspect for us during the development of PT Magic was to make this function as transparent and comprehensible as possible for the user. So a user is able to watch and understand what the addon does and why it does that. Not just switching and flipping things over that noone is able to see through.  
To achieve this level of transparency we also developed a monitor application that enables us (the users) to observe the PT Magic's actions without having to stare at a command line window and reading log files. Well, and after we started to develop the monitor app we also included other tools into it like the Sales Analyzer and DCA Calculator to get rid of our Google Spreadsheets.  

### Q: How does PT Magic Differ from similar addons in your opinion?
A: We never used any other addons for Profit Trailer so we are not really able to judge about what other addons do and how this is comparable with PT Magic.  
But looking at the feedback we are receiving from PT Magic users, it seems like PT Magic may be quite flexible regarding its settings. For example we just had a user this week who had his mind blown as we told him that he may use PT Magic to alter ANY Profit Trailer setting, including DCA buy triggers or indicator properties like EMA_period if necessary. The reason for this is simply that we do not use any "self-made" variables for the Profit Trailer settings, we just use the Profit Trailer setting variables as they are so we do need to replicate and rename them.  
This also enables PT Magic to adopt to any changes that the Profit Trailer team may release to their settings just on-the-fly without the necessity for us to develop and release an update of the addon. I know for example that Profit Trailer will provide settings for pair specific buy_triggers for DCA in a future update. PT Magic will support this just when PT will release this new feature as we simply take these new variables (whatever they may look like) and use them.

### Q: You could have kept PT Magic to yourself and made money using this product for yourself… why release it to the public and release it for free?
A: Well, at first our intention was purely egoistic as we planned to just develop something for us to replace our Google spreadsheets with Profit Trailer stats. But after we finished the development of the initial version in about 2 weeks of doing development in our spare time, we put some thoughts into how we want to move forward with this addon.  
So after some discussions we decided to release this for free on GitHub for several reasons. One major reason for us is, that when we wanted to sell this tool with licenses, we would have to develop the licensing, provide a licensing server, found a business or private company to receive the payments (that's mandatory here in Germany), make ourselves familiar with how to pay taxes on Bitcoin (or Cryptocurrency) payments etc.  
That was something we both didn't want to do. We both have fulltime jobs working as professional software developers, have families and putting effort and additional money (founding the company, tax consultant etc.) was way too much overhead for a project that was developed in such a short timeframe.  
Another reason is that we both are very familiar with the classic Microsoft .NET Framework, but this was our first project that was built with .NET Core 2.0 on a platform independant basis. So to learn more from how to setup these kind of projects on multiple platforms we thought it would be great to release it to the public and receive feedback on how users make this project able to run on Linux or Mac OS systems. Right now, just two weeks after the initial release we already learned so much about possible issues, problems and their solutions from our users, that this is pure profit for us not only doing software development as a hobby but also being able to apply this experience in our work life.  

### Q: Is this a beta product for a possible Trading Bot in the future?
A: No. We don't have the time to develop and support a full scope Trading Bot.  

### Q: Do you find it offensive that many people are asking for your code?
Q: No. In fact we think most people asking to make this project open source do not even know what this means for any project. Even if we would, I doubt that more than 1% of the people yelling for open source would be able to understand and judge the source code or understand what it means to maintain an open source project with developers all over the world. 
However, we don't feel offended by these requests. But we also don't care much about it. We do understand the scepticism but if someone doesn't trust our project or us as persons: Don't use the addon. Go and use other available products. We don't care.  
We did not release this to get attention or to bring this onto everyone's Profit Trailer machine. In fact we did literally no promotion at all. We never actively contacted anyone to talk about this or promote it, we just released this on GitHub silently and the rest is "history" as you know.  

### Q: Are there any plans for any other add-ons?
A: No. We don't have any plans to do other addons for Profit Trailer. Especially after the unexpected level of attention that this project already has drawn to us.  

### Q: Do you get defensive towards people who claim your product could be malicious?
A: Not really. We endorse people to be cautious of what they bring to their machines. Every piece of software or even every file you grab from the web may cause harm to your machine, your data and to your belongings. We always said that we do understand the scepticism. As we said already: if you don't trust it, don't use it. We have no problem with that at all.  
However, other claims like the one that we have stolen code from some other addons or whatever other allegation is amusing us and feeling more like a compliment because some people obviously think that there have to go months of development into an addon like PT Magic.  

### Q: Do you believe that PT Magic can replace PtTracker and similar addons?
A: As we already stated, we never used other addons for Profit Trailer. We only know them from videos or a brief look at their websites and we think there are some solid products out there and if PT Magic is pushing other addon's developers to speed up their development or extend their addons, the addon authors and especially the users will profit from it on the long run.  

### Q: In making PT Magic and releasing the add-on for free, this hurts the competitor similar addons, was this the purpose for PT Magic? 
A: No. I think the reasons for why we released this for free have been explained above, but it was never our intention to trigger any feelings with PT Magic.  

### Q: Do you intend to sell this add-on?
A: No. PT Magic will stay free for the reasons already explained above.
