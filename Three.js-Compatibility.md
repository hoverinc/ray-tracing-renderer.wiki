The Ray Tracing Renderer is intended to be a drop-in replacement for the WebGLRenderer. But this goal is a work-in-progress and several significant Three.js features have yet to be implemented. This page documents which features are currently supported.

## Supported
* [Object3D](https://threejs.org/docs/#api/en/core/Object3D)
* [BufferGeometry](https://threejs.org/docs/#api/en/core/BufferGeometry)
* [MeshStandardMaterial](https://threejs.org/docs/#api/en/materials/MeshStandardMaterial)
  * .color
  * .map
  * .metalness
  * .metalnessMap
  * .normalMap
  * .normalScale
  * .roughness
  * .roughnessMap
* [Mesh](https://threejs.org/docs/#api/en/objects/Mesh)
* [DirectionalLight](https://threejs.org/docs/#api/en/lights/DirectionalLight)
* [Ambient Light](https://threejs.org/docs/#api/en/lights/AmbientLight)
* [new] [SoftDirectionalLight](https://github.com/hoverinc/ray-tracing-renderer/wiki/SoftDirectionalLight)
* [new] [EnvironmentLight](https://github.com/hoverinc/ray-tracing-renderer/wiki/EnvironmentLight)

## Not Supported
* [Geometry](https://threejs.org/docs/#api/en/core/Geometry)
* [Fog](https://threejs.org/docs/#api/en/scenes/Fog)
* Non-Mesh objects (SkinnedMesh, Sprite, etc.)
* Non-MeshStandardMaterial materials (ShaderMaterial, MeshPhongMaterial, etc.)
