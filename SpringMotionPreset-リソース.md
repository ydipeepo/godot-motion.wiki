バネアニメーションのプリセットを定義するためのリソースです。

<br />

## 目次

**[プロパティ](#プロパティ)**

* [`stiffness`](#power) <sup>**export**</sup>
* [`damping`](#time_constant) <sup>**export**</sup>
* [`mass`](#rest_delta) <sup>**export**</sup>
* [`rest_delta`](#prefer) <sup>**export**</sup>
* [`rest_speed`](#prefer) <sup>**export**</sup>
* [`limit_overdampig`](#prefer) <sup>**export**</sup>
* [`limit_overshooting`](#prefer) <sup>**export**</sup>

<br />

## プロパティ

`SpringMotionPreset` は以下のプロパティを公開します。

<br />

### `stiffness`
<sup>`: float`</sup> <sup>**export**</sup>

アニメーションの剛性。

<br />

### `damping`
<sup>`: float`</sup> <sup>**export**</sup>

アニメーションの減衰。

<br />

### `mass`
<sup>`: float`</sup> <sup>**export**</sup>

アニメーションの質量。

<br />

### `rest_delta`
<sup>`: float`</sup> <sup>**export**</sup>

アニメーションを休止させる位置デルタ。

<br />

### `rest_speed`
<sup>`: float`</sup> <sup>**export**</sup>

アニメーションを休止させる速度。

<br />

### `limit_overdamping`
<sup>`: bool`</sup> <sup>**export**</sup>

アニメーションが過減衰とならないよう制限するかどうか。

<br />

### `limit_overshooting`
<sup>`: bool`</sup> <sup>**export**</sup>

アニメーションがオーバーシュートしないよう制限するかどうか。

<br />
