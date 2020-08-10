
All code conforms to [PSR-12](https://www.php-fig.org/psr/psr-12/) standards.  All code is written with defensive programming in mind, with custom exceptions, try/catch blocks, redirects with status messages and plenty of error logging.


```php

    /**
     * Get Category info by ID
     * @param int $id
     * @return mixed
     */
    public function getCategory(int $id)
    {
        if (!$id || $id === 0) {
            throw new CategoryException('No Category ID given -- '. __CLASS__.'/'.__METHOD__);
        }
        try {
            return DB::select('CALL CategoryGetAllInfoByUser(?,?)', [$id, Auth::id()]);
        } catch (QueryException | Throwable $e) {
            Log::error('DB Error -- '. __CLASS__.'/'.__METHOD__. '/'.$e->getMessage());
            return redirect('home')->with('status', 'Category types do not exist');
        }
    }

    /**
     * Create Category home page data
     * @param int $id
     * @return \Illuminate\Contracts\View\Factory|\Illuminate\Http\RedirectResponse|\Illuminate\Routing\Redirector|\Illuminate\View\View
     */
    public function index(int $id)
    {
        try{
            $category = CategoryRepository::getCategory($id);
            $types = CategoryRepository::getTypeAllCache($id);
            return view('back.categories.index', [
                'types' => $types,
                'category' => $category
            ]);
        }catch (Throwable $e){
            Log::error($e->getMessage());
            return redirect('home')->with('status', 'Category does not exist');
        }

    }
```