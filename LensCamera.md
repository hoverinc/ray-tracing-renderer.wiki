Extends [PerspectiveCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera). This class models a [thin lens](https://en.wikipedia.org/wiki/Thin_lens) to produce a photorealistic depth-of-field effect.

**LensCamera does not work in the latest version!**

## Constructor
### [LensCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera) ( fov : `Number`, aspect: `Number` )

## Properties

### .aperture : `Number`  
Specifies the size of the opening of the lens. Higher values result in less depth of field and more blurring for objects outside the focal point. Default is `0.01`.
### .focus : `Number`  
Specifies the distance to the focal point. Objects away from this distance will be more out of focus. Default is `10`.
