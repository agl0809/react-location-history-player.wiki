## Testing react components 

### Shadow Renderer
[React Doc](https://reactjs.org/docs/shallow-renderer.html)

Shallow rendering lets you **render a component “one level deep”**. The child components are not instantiated or rendered. This does not require a DOM.


#### Installing
```shell
 npm i --save-dev react-test-renderer
```

#### Usage
```javascript
import ShallowRenderer from 'react-test-renderer/shallow';
import LocationHistoryMap from 'components/LocationHistoryMap';
import GoogleMap from 'google-map-react';

    const renderer = new ShallowRenderer();

    renderer.render(<LocationHistoryMap
      zoom={GM_ZOOM}
      centerLat={GM_CENTER_LAT}
      centerLng={GM_CENTER_LNG}
      gmKey={GM_KEY}
      language={GM_LANGUAGE}
      region={GM_REGION}
      libraries={GM_VISUALIZATION}
      coordinates={coordinates}/>);

    const result = renderer.getRenderOutput();

    expect(result.type).toBe(GoogleMap);
    expect(result.props.defaultZoom).toBe(GM_ZOOM);
```

### Test Renderer
[React doc](https://reactjs.org/docs/test-renderer.html) | [npm](https://www.npmjs.com/package/react-test-renderer) | [github](https://github.com/facebook/react/tree/master/packages/react-test-renderer)

Provides a React renderer that can be used to render React components to pure JavaScript objects, without depending on the DOM.

This package makes it easy to grab a snapshot of the platform view hierarchy (similar to a DOM tree) rendered by a React DOM or React Native component without using a browser or jsdom.

#### Installing
```shell
 npm i --save-dev react-test-renderer
```

#### Usage
```javascript
import TestRenderer from 'react-test-renderer';
```

You can use 
[Jest’s snapshot testing feature](https://facebook.github.io/jest/blog/2016/07/27/jest-14.html) 
to automatically save a copy of the JSON tree to a file and check in your tests that it hasn’t changed.
```javascript
const renderer = TestRenderer.create(<LocationHistoryMap/>);

renderer.toJSON();
```
You can also traverse the output to find specific nodes and make assertions about them.

```javascript
import TestRenderer from 'react-test-renderer';
import LocationHistoryMap from 'components/LocationHistoryMap';
import GoogleMap from 'google-map-react';

const renderer = TestRenderer.create(<LocationHistoryMap />);
const instance = renderer.root;

expect(instance.findByType(GoogleMap).props.defaultZoom).toBe(13);
```

### Links
#### ReactTestUtils | [React doc](https://reactjs.org/docs/test-utils.html) | 
Makes it easy to test React components in the testing framework of your choice.

[Testing React apps with Jest](https://facebook.github.io/jest/docs/en/tutorial-react.html#content)