Sometimes you want to render your regular app objects like a Occams::Cms::Page. Enter the Occams::Cms::WithFragments concern.

# Let's assume we have an instance of our BoringModel
boring_model = BoringModel.first
# Set some blocks that match the layout we defined in the class...
boring_model.blocks_attributes = [{ :identifier => 'random_content', :content => 'not so boring anymore ;-)' }]

boring_model.render
#=> "<p>not so boring anymore ;-)</p>"
````

Here are the steps to take:
1. Add `include Occams::Cms::WithFragments` in your model.
2. Add a `content_cache` column to your objects table.
3. Associate your object with a occams layout. `Occams::Cms::WithFragments` adds
````
belongs_to :layout, class_name: "Occams::Cms::Layout"
````
4. Associate your object to occams fragments which store the content that will be rendered. `Occams::Cms::WithFragments` adds
````
has_many :fragments,
    class_name: "Occams::Cms::Fragment",
    as:         :record,
    autosave:   true,
    dependent: :destroy
````
5. Profit!

For further information, see the `Occams::Cms::WithFragment` module, which is also used by `Occams::Cms::Page` to handle the relationship between comfy pages and fragments. Dogfooding for the win! Remember, 'blocks' are now called fragments.

Links
* The Occams::Cms::WithFragment concern - https://github.com/avonderluft/occams/blob/main/app/models/concerns/occams/cms/with_fragments.rb
