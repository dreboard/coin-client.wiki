
All code conforms to [PSR-12](https://www.php-fig.org/psr/psr-12/) standards.


```php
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
            return redirect('home')->with('status', 'Your request is not valid');
        }

    }
```