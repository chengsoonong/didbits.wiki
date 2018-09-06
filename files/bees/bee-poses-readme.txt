The bee-poses.file is consists of pose labels for image in the dataset.

It is structured as a list of dictionaries. An example of dictionary is below:
```json
{
  "abdomen": [183.6005993150685, 167.7251712328767],
  "difficult": false,
  "head": [233.7277932363014, 134.3200984589041],
  "left antenna": [221.2229238013699, 96.0808540239726],
  "left wing": [132.8173159246575, 134.865207619863],
  "path": "Afranthidium repetitum/Addison Rd Haphazard Tanya male 04.12.13.JPG",
  "right antenna": [281.4558540239726, 118.2540667808219],
  "right wing": null,
  "size": [427, 285],
  "thorax": [206.9031999143835, 146.0611622431507]
}
```

Every dictionary represents one image. It is composed of 10 keys. `path` is the
path of the image relative to the main directory of the dataset. `size` is the
size of the image in pixels (as a length 2 list of integers). `difficult` is a
binary flag, which is `true` if the human labeller found the image to be
difficult to label and `false` otherwise.

The remaining seven keys are `abdomen`, `head`, `left antenna`, `left wing`,
`right antenna`, `right wing`, and `thorax`. Those describe the position of the
respective part of the bee's body. When it is known, the value is a length 2
list [x, y], where x and y are coordinates in pixels with the origin in the
bottom left. Where the position of the body part is unknown, the value is
`null`.
