Welcome to the our-planet-sequencer wiki!


## メモ

* ループシーケンサーの実装方法
  * mohayonao/web-audio-sequencer を使う？
    * web-audio-scheduler は連続した時間を扱うけど、ループシーケンサーは 4 小節を繰り返したりするから、その部分を独自で実装する必要あり
    * ループシーケンサー側のデータを、web-audio-scheduler によせた形に変換してスケジュールすべきなのかもしれない
    * pause の場合と stop の場合の時間の扱い方