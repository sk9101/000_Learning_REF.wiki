Snippet to add noise

```
//initialize noise with params 
vector freq = chv("frequency");
vector offset = chv("offset");
float amp = chf("amplitude");
int turb = chi("turbulence");
float rough = chf("roughness");
float att = chf("attenuation");

float theNoise = (onoise(@P*freq - offset, turb, rough, att) * amp) + chf("overall_noise_offset");
```