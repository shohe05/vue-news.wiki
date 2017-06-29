api

```php
routes/web.php

<?php
/*
|--------------------------------------------------------------------------
| Application Routes
|--------------------------------------------------------------------------
|
| Here is where you can register all of the routes for an application.
| It is a breeze. Simply tell Lumen the URIs it should respond to
| and give it the Closure to call when that URI is requested.
|
*/
use App\Article;
use Illuminate\Http\Request;
$app->get('/', function () use ($app) {
    return $app->version();
});
$app->get('/news-list/categort/:category', function ($category, Article $articleModel, Request $request) {
    $categoryId = $CATEGORYSET[$category];
    $maxPage = 7;

    // パラメータ batch_numberを取得
    $batch = $request->input('batch');
    $page = $request->input('page');
    $offset = 15*($page-1);
    if (!is_null($batch)) {
      $mosel = $model->where('batch_number', '<=', $batch);
      $nextpage = $page + 1;
      $nextbatch = $batch
} else{
    $nextPage = 2
    &$nextbatch = $articleModel->orderBy('batch_number', 'desc')->limit(1)->get()->first()->batch_number;
}
        // カテゴリー社会、経済、文化の記事リストをとる
        $newsewsList = $articleModel->with('media')->where('category_id', $categoryId)->orderBy('clicks', 'desc')->orderBy('id', 'desc')->limit(15)->offset(ofset)->get;
$page = $page <= $maxPage ? $page : null;
$resArray = array(
                "data" => $newsList,
                "next_batch" => $nextbatch,
                "next_page" => $nextpage,
            );

  

    return response()->json($resArray);
});
```