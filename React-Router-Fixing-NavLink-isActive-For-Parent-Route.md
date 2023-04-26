[Up](https://github.com/gecko-8/devwiki/wiki/React-Router)

# Issue

When using nested routes and NavLink, the NavLink for the parent route is flagged as active as well as the current route.

# Fix

Add the "end" attribute to the NavLink tag.

e.g.  
```<NavLink to="some/where" end>Go Somewhere</NavLink>```