## Add new widget file

All available widgets are listed in cogboard-webapp/src/components/widgets/types. Create new file or copy any existing widget. Remember to keep filename convention - WidgetNameWidget.js. Widget is a React functional component which consume props from the backend server.

**The very basic structure of the widget component looks as follows:**

```javascript
import React from 'react';

import Typography from '@material-ui/core/Typography';

const DefaultWidget = () => {
  return (
    <Typography color="textSecondary" variant="subtitle2">
      Default content
    </Typography>
  );
};

export default DefaultWidget;
```

