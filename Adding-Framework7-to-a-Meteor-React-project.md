`npm install --save framework7 framework7-react`

At `client/main.jsx` add:

```
import 'framework7/dist/css/framework7.material.min.css';
import 'framework7/dist/css/framework7.material.colors.min.css';
```

Still inside `client/main.jsx`, change the id of the element on which React will be rendered to `root`:

```
ReactDOM.render(<App />, document.getElementById('root'));
```

At `client/main.html` add the following lines to the `<head>` element, if you haven't:

```
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no, minimal-ui">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black">
```

Still inside `client/main.html`, change the element on which React will be rendered to a `<span>` with the id `root`:

```
<span id="root"></span>
```

Now, inside your entry component (usually `App.jsx`), add the following:

import {
	Framework7App, Statusbar, Panel, View, Navbar, Pages, Page, ContentBlock, ContentBlockTitle,
	List, ListItem, Views, NavLeft, Link, NavCenter, NavRight, GridRow, GridCol, Button, Popup,
	LoginScreen, LoginScreenTitle, ListButton, ListLabel, FormLabel, FormInput
} from 'framework7-react';



