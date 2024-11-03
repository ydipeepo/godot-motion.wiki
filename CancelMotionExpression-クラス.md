キャンセルを構成するためのメソッドを含むクラスです。

> [!NOTE]
> [`MotionExpression`](./motionexpression-クラス) から派生したクラスです。

<br />

## 目次

**[メソッド](#メソッド)**

* [`preset`](#preset) <sup>**virtual**</sup> <sup>**override**</sup>
* [`delay`](#delay) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_default`](#process_default) <sup>**virtual**</sup> <sup>**override**</sup>
* [`process_physics`](#process_physics) <sup>**virtual**</sup> <sup>**override**</sup>
* [`at`](#at)

<br />

## メソッド

`CancelMotionExpression` は以下のメソッドを公開します。

<br />

### `preset`
<sup>`(value: String) -> CancelMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このキャンセルに対しプリセットを適用します。

> [!TIP]
> 設定はプリセットで上書きされます。

<br />

### `delay`
<sup>`(value: float) -> CancelMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このキャンセルを開始するまでの遅延を設定します。

<br />

### `process_default`
<sup>`() -> CancelMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このキャンセルをアイドルフレームで処理するよう設定します。

> [!TIP]
> デフォルトでアイドルフレームで処理されます。

<br />

### `process_physics`
<sup>`() -> CancelMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

このキャンセルを物理フレームで処理するよう設定します。

<br />

### `at`
<sup>`(value: Variant) -> CancelMotionExpression`</sup> <sup>**virtual**</sup> <sup>**override**</sup>

終点を設定します。

> [!TIP]
> 省略するとキャンセル開始直後の位置が終点となります。

<br />
