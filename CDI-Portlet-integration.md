Until the portlet specification is updated to describe CDI support, this page records how Portlet/CDI integration should work. Currently signed up to support this are:

* Red Hat, Inc. - JBoss. Ken Finnigan (GateIn & JBoss Portlet Bridge)
* Liferay - Neil Griffin
* Oracle - Michael Friedman

Injection into Portlets and Portlet Filters
-------------------------------------------

Injection into _portlets_ and _portlet filters_, as occurs for _servlets_ and _servlet filters_, is supported.

Request Scope
-------------

The request scope is active during:

* the `Portlet.processAction()` method,
* the `Portlet.render()` method,
* the `EventPortlet.processEvent()` method or 
* the `ResourceServingPortlet.serveResource()` method 

of any portlet request.

The request scope is also active during:

* the `ActionFilter.doFilter()` method,
* the `EventFilter.doFilter()` method,
* the `RenderFilter.doFilter()` method,
* or the `ResourceFilter.doFilter()` method

of any portlet filter.

The request scope is destroyed at the end of the portlet request, after any:

* `Portlet.processAction()` method,
* `Portlet.render()` method,
* EventPortlet.processEvent()` method or
* `ResourceServingPortlet.serveResource()` method,

and after all:

* `ActionFilter.doFilter()` methods, 
* `EventFilter.doFilter()` methods, 
* `RenderFilter.doFilter()` methods, and 
* `ResourceFilter.doFilter()`.

If the context is activated or destroyed due to a portlet request, an event with qualifier `@Initialized(RequestScoped.class)` should be fired when the request context is initialized and an event with qualifier `@Destroyed(RequestScoped.class)` should be fired when the request context is destroyed. The event payload is the `ServletRequestEvent`.

Session Scope
-------------

The session scope is active during:

* the `Portlet.processAction()` method,
* the `Portlet.render()` method,
* the `EventPortlet.processEvent()` method or
* the `ResourceServingPortlet.serveResource()` method 

of any portlet request.

The session scope is also active during

* the `ActionFilter.doFilter()` method,
* the `EventFilter.doFilter()` method,
* the `RenderFilter.doFilter()` method, or 
* the `ResourceFilter.doFilter()` method

of any portlet filter.

The session context is shared between all portlet requests that occur in the same portlet session for the same portlet window.

The session context is destroyed:

* when the `PortletSession` times out, after all `HttpSessionListener`s have been called, and 
* at the very end of any request in which `invalidate()`  was called, after all filters and `ServletRequestListener`s have been called.

An event with the `HttpSessionEvent` as payload and with qualifier `@Initialized(SessionScoped.class)` is fired when the session context is initialized and an event with qualifier `@Destroyed(SessionScoped.class)` when the session context is destroyed.

Application Scope
-----------------

The application scope is active during:

* the `Portlet.processAction()` method,
* the `Portlet.render()` method,
* the `EventPortlet.processEvent()` method or
* the `ResourceServingPortlet.serveResource()` method

of any portlet request.

The application scope is also active during:

* the `ActionFilter.doFilter()` method,
* the `EventFilter.doFilter()` method,
* the `RenderFilter.doFilter()` method, or
* the `ResourceFilter.doFilter()` method

of any portlet filter.

An event with qualifier `@Initialized(ApplicationScoped.class)` is fired when the application context is initialized and an event with qualifier `@Destroyed(ApplicationScoped.class)` is fired when the application is destroyed. The event payload is the `ServletContextEvent`.