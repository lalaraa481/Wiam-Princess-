float bell(float x, float radius) {
  float d = x / radius;
  return exp(-d * d);
}

float breeze(float s) {
  float tide = sin(6.9 * s - 3.0 * time);
  float gust = sin(13.0 * s - 5.0 * time + tide);
  return 0.081 * tide + 0.026 * gust;
}

float fold(float s) {
  float wave = 21.0 * s - 5.0 * time;
  float curl = sin(wave + 1.2 * sin(8.0 * s - time));
  return curl + 0.27 * sin(2.3 * wave + time * 1.5);
}

vec2 curtain(float s) {
  float wind = breeze(s);
  float x = 2.27 * s - 0.14;
  x -= 1.08 * smoothstep(0.36, 0.68, s + wind * 0.22);
  float y = 0.075 + 0.49 * s;
  y += 0.039 * sin(8.1 * s - time * 3.0 + 0.64);
  return vec2(x + wind, y + 0.23 * wind);
}

vec2 stream(float s) {
  float arc = sin(4.8 * s + 0.55 * sin(time));
  float y = 0.47 + 0.161 * s - 0.022 * arc;
  float x = s - 0.11 + 0.55 * breeze(s);
  return vec2(x, y);
}

float striation(float u) {
  float a = 135.0 * u - 7.0 * time;
  float b = 244.0 * u + 3.0 * time;
  float line = sin(a + 2.6 * sin(b * 0.33 + 0.01 * time));
  return 0.87 + 0.31 * line + 0.21 * sin(b);
}

float current(float s) {
  float sweep = 12.2 * s - 4.0 * time;
  float pulse = cos(sweep + 0.93 * sin(2.0 * time));
  float spark = cos(27.0 * s - 7.0 * time);
  return 0.74 + 0.32 * pulse + 0.127 * spark;
}

float heightAt(float s) {
  float swell = sin(15.0 * s - time * 3.0);
  float wind = cos(8.1 * s + time * 2.0);
  return 0.27 + 0.068 * swell + 0.047 * wind;
}

vec2 fieldLine(vec2 foot, float altitude) {
  float fan = 0.65 * (foot.x - 0.52) + 0.43;
  return foot - altitude * vec2(fan, 1.0);
}
