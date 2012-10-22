Until the portlet specification is updated to describe CDI support, this page records how Portlet/CDI integration should work. Currently signed up to support this are:

* Red Hat, Inc. (JBoss) - Ken Finnigan (GateIn & JBoss Portlet Bridge)
* Liferay - Neil Griffin
* Oracle - Michael Freedman
* eXoplatform - Julien Viet (GateIn Portlet Container lead)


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

Conversation Scope
------------------

Any portlet request has exactly one associated conversation. The conversation associated with a portlet request is determined at the beginning of the request before calling any `Portlet.processAction()` method, `Portlet.render()` method, `EventPortlet.processEvent()` method or `ResourceServingPortlet.serveResource()` method of any portlet in the web application and during the `ActionFilter.doFilter()` method, the `EventFilter.doFilter()` method, the `RenderFilter.doFilter()` method, or the `ResourceFilter.doFilter()` method of any portlet filter.

If the conversation associated with the current portlet request is in the *transient* state at the end of a servlet request or a portlet request, it is destroyed, and the conversation context is also destroyed.

If the conversation associated with the current portlet request is in the *long-running* state at the end of a  a portlet request, it is not destroyed. The long-running conversation associated with a request may be propagated to any portlet request via use of a request parameter named `cid` containing the unique identifier of the conversation. The application must manage this request parameter.</para>

If the current portlet request is a JSF request, and the conversation is in *long-running& state, it is propagated according to the following rules:

* The long-running conversation context associated with a request that renders a JSF view is automatically propagated to any faces request (JSF form submission) that originates from that rendered page.
* The long-running conversation context associated with a request that results in a JSF redirect (a redirect resulting from a navigation rule or JSF `NavigationHandler`) is automatically propagated to the resulting non-faces request, and to any other subsequent request to the same URL. This is accomplished via use of a request parameter named `cid` containing the unique identifier of the conversation.

When no conversation is propagated to a portlet request, or if a request parameter named `conversationPropagation` has the value `none` the request is associated with a new transient conversation.

All long-running conversations are scoped to a particular portlet session and may not cross session boundaries.

In the following cases, a propagated long-running conversation cannot  be restored and reassociated with the request:

* When the portlet session is invalidated, all long-running conversation contexts created during the current session are destroyed, after any `Portlet.processAction()` method, `Portlet.render()` method, `EventPortlet.processEvent()` method or `ResourceServingPortlet.serveResource()</literal> method of any portlet in the web application method completes.
* The container is permitted to arbitrarily destroy any long-running conversation that is associated with no current portlet request, in order to conserve resources.

An event with the `ServletRequestEvent` as the payload and with qualifier `@Initialized(ConversationScoped.class)` is fired when the  conversation context is initialized and an event with qualifier `@Destroyed(ConversationScoped.class)` when the conversation context is destroyed.

Relationship to CDI specification and TCK
-----------------------------------------

This document describes the integration of CDI with portlets agreed on unofficially by a number of vendors. This document does not describe compatibility requirements for CDI implementations and is not tested by the CDI TCK.

When the portlet spec is updated to define CDI integration, that will take precedence over this document.