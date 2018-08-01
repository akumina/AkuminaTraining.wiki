# Applies to
Akumina Foundation 3.4 and above

# Overview
The Akumina framework has a built in caching subsystem that is used in the front end framework. This article will detail how caching is used inside Akumina, the strategy surrounding using the cache, and the implementation of caching in your own widgets.

> Note, this deals exclusively with front end caching; in other words, how components within JavaScript cache data and other objects.

Caching at its core will hold data in memory, removing the need to call a data source (which can be an resource expensive operation) for the time the data is is memory (the cache duration).

# Technical details
For front end caching of widget data, views, etc., Akumina uses a feature of modern browsers called the **localStorage**. This is a persistent client side cache, that is used to store data. You can read more about the localStorage at the developer.mozilla.org [documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage).

Since localStorage cache does not have the concept of expiration, we additionally leverage a wrapper component that provides this capability. So in this way we provide a timed caching mechanism that is used throughout the framework.

# Caching levels
The Akumina framework provides several caching levels by default, detailed in the article [Caching: Modifying Site Caching](https://github.com/akumina/AkuminaTraining/wiki/Caching:-Modifying-Site-Caching).

# Caching Strategy
The overall goal with caching is to make the site more performant while retaining the ability to deliver content to users in a timely manner. To this end, a properly executed caching strategy will be tuned to the data being shown.


# Implementation: APIs
The Akumina 

# References
* [Caching: Modifying Site Caching](https://github.com/akumina/AkuminaTraining/wiki/Caching:-Modifying-Site-Caching)
* [Caching: Modifying Widget Caching Settings](https://github.com/akumina/AkuminaTraining/wiki/Caching:-Modifying-Widget-Caching-Settings)