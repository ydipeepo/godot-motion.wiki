プリセットを XDUT Motion に登録するためのノードです。

> [!TIP]
> このノードがシーンツリーに追加されている限り、このノードで定義したプリセットが利用可能になります。

> [!IMPORTANT]
> 既に存在するプリセットと同一の名前のプリセットを登録すると、後から登録されたプリセットが優先されます。

<br />

## 目次

**[プロパティ](#プロパティ)**

* [`presets`](#presets) <sup>**export**</sup>

<br />

## プロパティ

`MotionPresetBank` は以下のプロパティを公開します。

<br />

### `presets`
<sup><code>: Array\[[MotionPreset](./motionpreset-リソース.md)\]</code></sup> <sup>**export**</sup>

[`MotionPreset`](./motionpreset-リソース.md) のリスト。インスペクターから操作します。

> [!TIP]
> 以下の [`MotionPreset`](./motionpreset-リソース.md) 派生を複数登録できます。
>
> * [`SpringMotionPreset`](./springmotionpreset-リソース)
> * [`GlideMotionPreset`](./glidemotionpreset-リソース)
> * [`TweenMotionPreset`](./tweenmotionpreset-リソース)
> * [`CancelMotionPreset`](./cancelmotionpreset-リソース)

<br />
