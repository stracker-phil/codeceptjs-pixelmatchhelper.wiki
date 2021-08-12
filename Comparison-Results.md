Both methods [`checkVisualDifferences()`](checkVisualDifferences) and [`getVisualDifferences()`](getVisualDifferences) return a Promise that resolves to the following "comparison results" object:

### `match` 

(boolean) - Whether the differences are within the allowed [tolerance](Comparison-Options#tolerance) level.

### `diffImage` 

(string) - Filename of the diff-file.

### `diffPixels`

(int) - Absolute count of different pixels.

### `totalPixels`

(int) - Absolute count of all pixels inside the image.

### `relevantPixels`

(int) - Absolute count of pixels, that are not [ignored](Comparison-Options#ignore) and inside the [bounds](Comparison-Options#bounds)-area.

### `difference`

(float) - Relative difference between both images. The percentage is calculated from the `diffPixels` and `relevantPixels` values.

## Sample

```js
const res = await I.getVisualDifferences("dashboard");

console.log('Match: ', res.match);
console.log('Diff-Image: ', res.diffImage);
console.log('Diff Pixels: ', res.diffPixels);
console.log('Total Pixels: ', res.totalPixels);
console.log('Relevant Pixels: ', res.relevantPixels);
console.log('Difference: ', res.difference);
```

----

[← Comparison Options](Comparison-Options) | [Samples →](Samples)