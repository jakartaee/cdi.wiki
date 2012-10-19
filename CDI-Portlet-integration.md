Until the portlet specification is updated to describe CDI support, this page records how Portlet/CDI integration should work. Currently signed up to support this are:

* Red Hat, Inc. - JBoss. Ken Finnigan (GateIn & JBoss Portlet Bridge)
* Liferay - Neil Griffin
* Oracle - Michael Friedman

Injection into Portlets and Portlet Filters
-------------------------------------------

Injection into _portlets_ and _portlet filters_, as occurs for _servlets_ and _servlet filters_, is supported.

Contexts
--------

The request context is active during:

* the `Portlet.processAction()` method,
* the `Portlet.render()` method,
* the `EventPortlet.processEvent()` method or 
* the `ResourceServingPortlet.serveResource()` method 

of any portlet request.

The request context is also active during:

* the `ActionFilter.doFilter()` method,
* the `EventFilter.doFilter()` method,
* the `RenderFilter.doFilter()` method,
* or the `ResourceFilter.doFilter()` method

of any portlet filter.

The request context is destroyed at the end of the portlet request, after any:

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