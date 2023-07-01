# Contents

- To Begin
  - [The Attribute Power]

## The Attribute Power

Attribute has power of marking codes with viewer or Editor only data.<br/>
Why should we write data that only belongs to `Edit Time`?<br/>
There have a lot of reason, for making foot notes, properties of code, compiling, ect.<br/>
But in this project we want the `attribute` is made to read by `Editor` of `Monobehaviour` or so called `Component`, to tell Unity Editor to draw in the `Inspector`. By that, we save time not write codes that repeatedly occurred in little context just to let `field` to be shown in the `Inspector`.

### Unity Attribute

```C#
[SerializeField]
private bool boolean
```
The class put inside the square bracket, `SerializeField`, is telling the Unity Editor.<br/>
The Unity Editor now will know the `field` named `boolean` wants to be serialized or saved.

### InEditor Attribute

```C#
[InEditor]
[SerializeField]
private bool boolean
```

Our attribute `InEditor` is made to tell our `BaseInEditor` to know that<br/>
`field` named boolean wants to be drawn and taken care of in `Inspecotr`.

### Summery

It is clean, fast and intuitive.<br/>
We want it for every user to do with little effort quickly creating friendly to view `Editor`.

