In addition to regular cubemaps, [kubi](https://github.com/indus/kubi) allows to generate two optimized mappings:
- **Equi-Angular Cubemap (EAC)**   
C.Brown (2017): [Bringing pixels front and center in VR video](https://blog.google/products/google-ar-vr/bringing-pixels-front-and-center-vr-video/) 
- **Optimized Tangens Cubemap (OTC)**   
M.Zucker & Y.Higashi (2018): [Cube-to-sphere Projections for Procedural Texturing and Beyond](http://jcgt.org/published/0007/02/01/paper.pdf) (Ch. 3.2 & Ch. 5)  

Both transforms are univariate and therefore very easy to implement. They both significantly reduce the distortion of the cubemap and thus optimize the pixel yield. However, support in other tools and libraries is rather scarce.

| error  | ltr: regular cubemap, EAC, OTC |
| :---:  | :---:  |
| area | ![error_area](https://github.com/indus/kubi/raw/main/img/error_area.png "error_area") 
| distance | ![error_distance](https://github.com/indus/kubi/raw/main/img/error_distance.png "error_distance") 

To ensure the correct representation of a transformed cubemap, the reverse transformation must be performed at some point. The following example shows this for the [OTC transformation](https://github.com/indus/kubi/blob/main/src/kubi/kubi.py#L70) in a fragment shader.
``` GLSL
//FRAGMENT SHADER for OTC

vec3 n = vNormal.xyz; // or vPosition

n /= max(max(abs(n.x),abs(n.y)),abs(n.z));
n = atan(n * tan(0.8687));

gl_FragColor = textureCube(otcSampler, n);

```

   
***

*(This is a copies a section of the [README.md](https://github.com/indus/kubi#readme) that allows to link directly without an anchor - I'm looking at you hackernews ;-)*
