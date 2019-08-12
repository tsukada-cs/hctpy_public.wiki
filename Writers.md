# Writers
Satpyではデータセットを複数のフォーマットで保存することができます。特定のWriterで使用可能な機能に関する詳細は下の表を参照してください。データセットの保存に置いて最も使用可能性の高いメソッドは`save_datasets()`です：
```
>>> scn.save_datasets(writer='simple_image')
```
`writer`パラメータはデフォルトで`geotiff`writerを使います。ほぼ全てのWriterに置いて共通のパラメータは`filename`と`base_dir`で、これはファイル名を自動的に指定して保存するためのものです：
```
>>> scn.save_datasets(
  ...     filename='{name}_{start_time:%Y%m%d_%H%M%S}.tif',
  ...     base_dir='/tmp/my_ouput_dir')
```
version 0.10での変更点：従来の*file_pattern* キーワード引数は、*save_dataset* メソッドのキーワード引数に一致するように*filename*に名前が変わりました。

|Description|Writer name|Status|
|---|---|---|
|GeoTIFF|`geotiff`|Nominal|
|Simple Image(PNG, JPEG, etc)|`simple_image`|Nominal|
|Ninjo TIFF(using `pyninjotiff`package)|`ninjotiff`|Nominal|
|NetCDF(Standard CF)|`cf`|Pre-alpha|
|AWIPS II Tiled SCMI NetCDF4|`scmi`|Beta|

## Available Writers
使用可能なwriterのリストを得るには*available_writers*関数を使います：
```
>>> from satpy import available_writers
>>> available_writers()
```

## Colorizing and Palettizing using user-supplied colormaps
##### Note
将来的には、この昨日群は`Scene`オブジェクトに統合されます。

ユーザー指定のカラーマップで画像を表示することができます。カラーマップはNumpyの(num, 3)型配列で指定でき、その作り方は以下の例をご覧ください。

このサンプルでは２色カラーマップを作成し、指定した温度範囲で色を補間する例を示します。範囲からはみ出た値には特定の色を割り当てます。
```
>>> import numpy as np
>>> from satpy.composites import BWCompositor
>>> from satpy.enhancements import colorize
>>> from satpy.writers import to_image
>>> arr = np.array([[0, 0, 0],[255, 255, 255]])
>>> np.save("/tmp/binary_colormap.npy", arr)
>>> compositor = BWCompositor("test", standard_name="colorized_ir_clouds")
>>> composite = compositor((local_scene[10.8], ))
>>> img = to_image(composite)
>>> kwargs = {"paletters": [{"filename": "/tmp/binary_colormap.npy",
...           "min_value": 223.15, "mac_value": 303.15}]}
>>> colorize(img, **kwargs)
>>> img.show()
```

これに似た書き方で、*colorize()* ではなく*palettize()* を使うことで、色の補間を行わない離散的な色付けが可能です。

*palettes* リストの様々なカラーマップと幅を決めることができ、それらが一緒にマージされて色付けを行います。カラーマップと色の幅がどのようにマージされるかについての詳細な情報は[trollimage](http://trollimage.readthedocs.io/en/latest/)を参照してください。

上記の例は、enhancementのYAML設定だとこのように書きます：
```
hot_or_cold:
  standard_name: hot_or_cold
  operations:
    - name: colorize
      method: &colorizefun !!python/name:satpy.enhancements.colorize ''
      kwargs:
        palettes:
          - {filename: /tmp/binary_colormap.npy, min_value: 223.15, max_value: 303.15}
```

## Saving multiple Scenes in one go
最初の方に述べたように、*Scene* データセットは`save_datasets()`メソッドを使うことで保存できます。しかし、複数の*Scene*を一つのオブジェクトとして扱ったり保存する方が、より効率的なこともあります。
```
>>> from satpy.writers import compute_writer_results
>>> res1 = scn.save_datasets(filename="/tmp/{name}.png",
...                          writer='simple_image',
...                          compute=False)
>>> res2 = scn.save_datasets(filename="/tmp/{name}.tif",
...                          writer='geotiff',
...                          compute=False)
>>> results = [res1, res2]
>>> compute_writer_results(results)
```
