This document will collect a summary of steps required to upgrade to the next major version of AppKit.

**The content of this document is work-in-progress and may change until the final release!**

## Server Configuration

In order to enable the new SiteProvider, which provides access to the current `Site` instance in the active UI thread, you have to add the following lines to the `web.xml` in the server configuration. This step is **required** as many new features will leverage the SiteProvider.

```xml
	<filter>
	  <filter-name>SiteProvider</filter-name>
	  <display-name>SiteProvider</display-name>
	  <filter-class>de.xwic.appkit.webbase.toolkit.app.SiteProvider</filter-class>
	</filter>
	<filter-mapping>
	  <filter-name>SiteProvider</filter-name>
	  <url-pattern>*.xwic</url-pattern>
	</filter-mapping>
```