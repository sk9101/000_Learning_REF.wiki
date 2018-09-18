Snippet to add noise

```c
//initialize noise with params 
vector freq = chv("frequency");
vector offset = chv("offset");
float amp = chf("amplitude");
int turb = chi("turbulence");
float rough = chf("roughness");
float att = chf("attenuation");

float theNoise = (onoise(@P*freq - offset, turb, rough, att) * amp) + chf("overall_noise_offset");
```


Calculate the inverse 4x4 transformation matrix - (strip down the live geo to 1 face which you wanna move and align to the [X, Y, Z] origin)

```c
int pt_left = chi("pt_0");
int pt_mid = chi("pt_1");
int pt_top = chi("pt_2");

vector midpt = point(0, "P", pt_mid);

vector v0 = normalize(midpt - point(0, "P", pt_left)); 
vector v1 = normalize(midpt - point(0, "P", pt_top)); 

vector orth = normalize(cross(v0, v1));

v1 = normalize(cross(v0, orth));

4@fullMatrix = set(v0, v1, orth);
translate(4@fullMatrix, midpt);
```