## Comments to using Cerium
* Cerium is collecting data from XML files, all Persons, Scenes and Prop should be storaged at res/scenes.xml, game settings at res/settings.xml and resources at res/data.xml
* All resources files should be storaged at appropriate catalogs, like <a href="https://github.com/bjornus/Cerium/tree/master/test">here</a>
* By moving and rotating Person, the all children are moving and rotating too.
* VertexArray is a surface on which it's possible to place texture.
* Buttons doesn't need VertexArray to be placed.
* Scriptable Prop adding feature of Scripting to Person. To modify the Person where the Scriptable is, just use one of methods from this table (example below)
* RigidBody Prop adding feature of colliding and gravitation. The Person will fall until it doesn't collides with other Person with RigidBody and "collideable" tag.
* While writing scripts, try to not declaring variables (by using methods like vec2:new()) in update function. Do it like <a href="https://github.com/bjornus/Cerium/blob/master/test/res/scripts/playerMovement.lua">this</a> script

## Welcome to the Cerium scripting wiki!
You can writing scripts for Cerium only in <a href="https://www.lua.org" taget="_blank">lua</a> language. To edit
scripts you can use many of text editors like <a href="https://notepad-plus-plus.org" target="_blank">Notepad++</a> or else text editors with support of lua syntax like <a href="https://www.sublimetext.com/3" target="_blank">Sublime Text 3</a> or <a href="https://atom.io" target="_blank">Atom</a>.

The pattern of lua script - 
```lua

-- Function running once, at start of game
function init()

end


-- Function running non-stop
function update(deltaTime)

end
```

The very simple movement script - 
```lua
local speed = 100

-- Function running once, at start of game
function init()

end


-- Function running non-stop
function update(deltaTime)
    if eventManager.isKeyPressed(KEY_RIGHT) then
        this.move(vec2.new(speed * deltaTime, 0))
    elseif eventManager.isKeyPressed(KEY_LEFT) then
        this.move(vec2.new(-speed * deltaTime, 0))
    elseif eventManager.isKeyPressed(KEY_UP) then
        this.move(vec2.new(0, -speed * deltaTime))
    end
end
```