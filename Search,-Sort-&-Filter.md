### Sort
Use the sort method to rearrange the listing order using any sort function you like.

```javascript
var blog = CMS();

var sortFunc = function(a, b) {
  if(a.title.toLowerCase() < b.title.toLowerCase()) return -1;
  if(a.title.toLowerCase() > b.title.toLowerCase()) return 1;
  return 0;
}

// sort(type, sortFunction)
blog.sort('posts', sortFunc);
```

### Search & Filter
Use the search method to search and filter items.

```javascript
var blog = CMS();
var searchValue = 'example';

// search(type, attribute, searchInput)
blog.search('posts', 'title', searchValue);
```
