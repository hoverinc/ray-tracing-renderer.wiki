Extends [Light](https://threejs.org/docs/#api/en/lights/Light). This class provides lighting from an HDRI map.
## Constructor
### [EnvironmentLight](https://threejs.org/docs/#api/en/lights/Light) ( map: [Texture](https://threejs.org/docs/#api/en/textures/Texture), color: `Integer`, intensity: `Float` )

## Properties
### .map : [Texture](https://threejs.org/docs/#api/en/textures/Texture)
The HDRI texture used to provide lighting. A compatible texture can be created with Three's [RGBELoader](https://github.com/mrdoob/three.js/blob/master/examples/js/loaders/RGBELoader.js). Otherwise, the texture can be created procedurally. In this case, the [encoding](https://threejs.org/docs/#api/en/textures/Texture.encoding) property should be set to `THREE.RGBEEncoding` and the `image` property should be an [ImageData](https://developer.mozilla.org/en-US/docs/Web/API/ImageData) object.