The Ray Tracing Renderer is intended to be a drop-in replacement for the WebGLRenderer. But this goal is a work-in-progress and several significant Three.js features have yet to be implemented. This page documents which features are currently supported.

The renderer supports everything listed below that is included in your Three.js [scene](https://threejs.org/docs/#api/en/scenes/Scene). Everything else is not renderable.

## Supported scene objects
* [Object3D](https://threejs.org/docs/#api/en/core/Object3D)
* [BufferGeometry](https://threejs.org/docs/#api/en/core/BufferGeometry)
* [PerspectiveCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera)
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
