This page explains how to use `samples API` in a static way, without full instantiation of **SwaggerUI**. `samples API` is an API that is responsible for transforming [JSON Schema Draft 4/5](https://json-schema.org/specification-links.html#draft-5) and [JSON Schema Draft 2020-12](https://json-schema.org/specification-links.html#2020-12) to example data delivered as [POJOs](https://masteringjs.io/tutorials/fundamentals/pojo), JSON, YAML or XML.

### [swagger-ui](https://www.npmjs.com/package/swagger-ui)

```js
import SwaggerUI from 'swagger-ui';

const system = new SwaggerUI.System({ 
  plugins: [
   SwaggerUI.plugins.JSONSchema5Samples,
   SwaggerUI.plugins.JSONSchema202012Samples 
  ],
  presets: [],
}).getSystem();

system.fn.jsonSchema5.getJsonSampleSchema({ type: "object", properties: { a: { type: "string" }} });
system.fn.jsonSchema202012.getJsonSampleSchema({ type: "object", properties: { a: { type: "string" }} });
```


### [swagger-ui-react](https://www.npmjs.com/package/swagger-ui)

```js
import SwaggerUI from 'swagger-ui-react';

const system = new SwaggerUI.System({ 
  plugins: [
   SwaggerUI.plugins.JSONSchema5Samples,
   SwaggerUI.plugins.JSONSchema202012Samples 
  ],
  presets: [],
}).getSystem();

system.fn.jsonSchema5.getJsonSampleSchema({ type: "object", properties: { a: { type: "string" }} });
system.fn.jsonSchema202012.getJsonSampleSchema({ type: "object", properties: { a: { type: "string" }} });
```

### API

API describes the shape of object attached to `system.fn` which serves as entry point to `samples API`.

### JSON Schema Draft 4/5 API

```js
jsonSchema5: {
  inferSchema,
  sampleFromSchema,
  sampleFromSchemaGeneric,
  createXMLExample,
  memoizedSampleFromSchema,
  memoizedCreateXMLExample,
  getJsonSampleSchema,
  getYamlSampleSchema,
  getXmlSampleSchema,
  getSampleSchema,
}
```

### JSON Schema Draft 2020-12 API

```js
jsonSchema202012: {
  sampleFromSchema,
  sampleFromSchemaGeneric,
  sampleEncoderAPI: encoderAPI,
  sampleFormatAPI: formatAPI,
  sampleMediaTypeAPI: mediaTypeAPI,
  createXMLExample,
  memoizedSampleFromSchema,
  memoizedCreateXMLExample,
  getJsonSampleSchema,
  getYamlSampleSchema,
  getXmlSampleSchema,
  getSampleSchema,
}
```