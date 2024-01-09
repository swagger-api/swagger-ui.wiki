> [!IMPORTANT]  
> By older versions we specifically refer to `React >= 16.8 <18`.

By default [swagger-ui](https://www.npmjs.com/package/swagger-ui) and [swagger-ui-react](https://www.npmjs.com/package/swagger-ui) npm packages come with latest version of [React@18](https://react.dev/blog/2022/03/29/react-v18). It's possible to use both _swagger-ui_ and _swagger-ui-react_ npm packages with older version of React. 

Let's say I'm my application integrates with _swagger-ui_ npm package and uses [React@17.0.2](https://www.npmjs.com/package/react/v/17.0.2). 

### npm

In order to inform `swagger-ui` npm package that I require it to use my React version, I need to use [npm overrides](https://docs.npmjs.com/cli/v9/configuring-npm/package-json#overrides).

```json
{
  "dependencies": {
    "react": "=17.0.2",
    "react-dom": "=17.0.2"
  },
  "overrides": {
    "swagger-ui": {
      "react": "$react",
      "react": "$react-dom",
      "react-redux": "^8"
    }
  }
}
```

It works the same for _swagger-ui-react_ npm package:

```json
{
  "dependencies": {
    "react": "17.0.2",
    "react-dom": "17.0.2"
  },
  "overrides": {
    "swagger-ui-react": {
      "react": "$react",
      "react": "$react-dom",
      "react-redux": "^8"
    }
  }
}
```

> [!NOTE]  
> The React and ReactDOM override are defined as a reference to the dependency. Since _react-redux@9_ only supports `React >= 18`, we need to use _react-redux@8_.


### yarn

In order to inform `swagger-ui` npm package that I require it to use my specific React version, I need to use [yarm resolutions](https://yarnpkg.com/cli/set/resolution).


```json
{
  "dependencies": {
    "react": "17.0.2",
    "react-dom": "17.0.2"
  },
  "resolutions": {
    "swagger-ui/react": "17.0.2",
    "swagger-ui/react-dom": "17.0.2",
    "swagger-ui/react-redux": "^8"
  }
}
```

It works the same for _swagger-ui-react_ npm package:

```json
{
  "dependencies": {
    "react": "17.0.2",
    "react-dom": "17.0.2"
  },
  "resolutions": {
    "swagger-ui-react/react": "17.0.2",
    "swagger-ui-react/react-dom": "17.0.2",
    "swagger-ui-react/react-redux": "^8"
  }
}
```

> [!NOTE]  
> The React and ReactDOM resolution cannot be defined as a reference to the dependency. Unfortunately *yarn* does not support aliasing like `$react` or `$react-dom` as *npm* does. You'll need to specify the exact versions.