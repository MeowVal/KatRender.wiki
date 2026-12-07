Query-based updates

Used for:

* Rendering
* Animation
* Physics
* Transform propagation

Example:

C#
`foreach (var (transform, velocity))
{
...
}`

# Event-based updates
Used for:

* WindowResized
* EntitySpawned
* EntityDestroyed
* AssetReloaded
* SceneLoaded

Example:

C#
`Publish(new WindowResizedEvent());`