## 従来の方法
- blade componentsが実装される前までは、@extend, @yield, @section といったディレクティブを使ってレイアウトを作成していた。
<br>
## 現在の方法
- blade componentsを利用する場合は、resources/viewsの下にcomponentsフォルダを作成して、その下にapp.blade.phpファイルを作成する。これが全体のベースになるレイアウト（htmlタグやheadタグ、bodyタグなどを規定する）
- そして@yieldではなく {{ $slot }} を使う。
- 次にapp.blade.phpをベースにしたwelcome.blade.phpでは、最初と最後に<x-app>と</x-app>タグを入れて、その中にapp.blade.phpの{{ $slot }}の部分に入れたいコンテンツを作成する。
- この<x-●●>の●にはいるのはapp.blade.phpというファイル名の.blade.phpを除いた文字列