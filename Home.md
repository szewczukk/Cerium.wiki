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
    if inputManager.isKeyPressed(KEY_RIGHT) then
        move(vec2.new(speed * deltaTime, 0))
    elseif inputManager.isKeyPressed(KEY_LEFT) then
        move(vec2.new(-speed * deltaTime, 0))
    elseif inputManager.isKeyPressed(KEY_UP) then
        move(vec2.new(0, -speed * deltaTime))
    end
end
```