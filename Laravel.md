# Set default values for a model
For simple values use:
````
protected $attributes = [
    'subject' => 'Hello world'
];
````
If you need to set a value from a function use:
````
public function __construct(array $attributes = []) {
    $attributes['date'] = date('Y-m-d');
    parent::__construct($attributes);
}
````

# Run code on/after model event
(`retrieved`, `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `restoring`, `restored`)
See https://laravel.com/docs/5.8/eloquent#events for full list of events

## Example
The example on this page will only allow for one active post.
````
class Post extends UxcrudModel
{
    public static function boot() {
        parent::boot();

        // Hook into the saved event which will fire after storing the data.
        self::saved(function ($model) {
            self::singleActivepost($model);
        });
    }

    public static function singleActivePost($model) {
        // If post is active de-active all other posts for this client
        if ($model->active == 1) {
            DB::table('post')
                // only update posts for same client
                ->where('client_id', $model->client_id)
                // only update active posts
                ->where('active', 1)
                // leave current post active
                ->where('id', '<>', $model->id)
                // de-active
                ->update(['active' => 0])
            ;
        }
    }
}
````
