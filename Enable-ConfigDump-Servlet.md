The ConfigDump Servlet is a very small utility to display the product configuration as a single HTML page. At this time, it does not include all the details, but it may be enhanced later on.

In der to include it, all you have to do is adding the following into your `web.xml` file:

    <servlet>
      <servlet-name>ConfigDump</servlet-name>
      <servlet-class>de.xwic.appkit.webbase.config.ConfigDumpServlet</servlet-class>
    </servlet>
  
    <servlet-mapping>
      <servlet-name>ConfigDump</servlet-name>
      <url-pattern>/cfgDump</url-pattern>
    </servlet-mapping>
