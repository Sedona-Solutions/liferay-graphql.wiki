# Limitations

## Liferay

1. This module is currently compatible only with **Liferay 7.1** and was tested on Liferay DXP 7.1.

2. Some "links" between entities are not implemented yet.

## GraphQL limits

1. Tracing is enable on many level of the GraphQL engine. Meaning, the received output might be bigger than expected.

2. Subscriptions are not implemented yet.

3. There is no UI to enable/disable some features (like more or less tracing). Moreover, it will be nice to have a UI like Swagger corresponding to the active schema. As the current schema is quite big, it will give a better comprehensive overview of the different possibilities of the module.
