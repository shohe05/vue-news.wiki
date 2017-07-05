```php
<?php

namespace App\Http\Controllers\Api\Category;

use App\Services\Contracts;

class ArticleController
{
    /**
     * @var ArticleSearcherInterface
     */
    protected $searcher;

    public function __construct(ArticleSearcherInterface $searcher)
    {
        $this->searcher = $searcher;
    }

    public function index(Request $request)
    {
        $searchResult = $this->searcher->search($request);

        return response()->json([
            'data' => $searchResult->getItems(),
            'next_page' => $searchResult->getNextPage(),
            'next_batch' => $searchResult->getNextBatch(),
        ]);
    }
}

namespace App\Services\Searchers;

class ArticleSearcher implements ArticleSearcherInterface
{
    public function __construct(ArticleRepositoryInterface $repository, BatchManager $batchManager)
    {
        $this->repository = $repository;
        $this->batchManager = $batchManager;
    }

    public function search(Request $request)
    {
        $this->repository->setCategory($request->route('category'));
        $this->repository->setBatch($this->batchManager->currentBatch());

        return $this->searchResult($this->repository->get($request->input('per_page')));
    }

    private function searchResult($result)
    {
        return new SearchResult($result, $this->batchManager);
    }

}

namespace App\Services\Searcher;

use Illuminate\Contracts\Pagination\Paginator;

class SearchResult
{
    public function __construct(Paginator $paginator, BatchManager $batchManager)
    {
        $this->paginator = $paginator;
        $this->batchManager = $batchManager;
    }

    public function getItems()
    {
        return $this->paginator->items();
    }

    public function getNextPage()
    {
        return $this->paginator->hasMorePages ? $this->paginator->currentPage() + 1, null;
    }

    public function getNextBatch()
    {
        return $this->batchManager->getCurrentBatch();
    }
}

namespace App\Repositories\Eloquent;

class EloquentArticleRepository implements ArticleRepositoryInterface
{
    const PER_PAGE_DEFAULT = 15;

    protected $builder;

    public function __construct(Article $entity)
    {
        $this->builder = $entity->query(); // メソッド名あってるかわからんけど
    }

    public function setCategory($categoryName)
    {
        $this->builder = $this->builder->whereHas('category', function($query) use ($categoryName) {
            $query->where('category_name', $categoryName);
        });
    }

    public function setBatch($batch)
    {
        $this->builder = $this->builder->where('batch_number', '<=', $batch);
    }

    public function get($perPage)
    {
        return $this->builder->paginate(is_null($perPage) ? self::PER_PAGE_DEFAULT : $perPage);
    }
}
```