-- ============================================
-- СКРИПТ: ПОЛЁТ + УДАЛЕНИЕ (С МЕНЮ ДЛЯ ТЕЛЕФОНА)
-- ============================================

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local HumanoidRootPart = Character:WaitForChild("HumanoidRootPart")

-- ============================================
-- НАСТРОЙКИ
-- ============================================

local Settings = {
    FlySpeed = 50,
    ModelsToDelete = {
        "Dummy",
        "Zombie",
        "NPC",
        "Barrel",
        "Tree"
    }
}

-- ============================================
-- СОЗДАНИЕ GUI (МЕНЮ ДЛЯ ТЕЛЕФОНА)
-- ============================================

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = LocalPlayer.PlayerGui
ScreenGui.Name = "FlyDeleteMenu"

-- Фон меню
local MainFrame = Instance.new("Frame")
MainFrame.Parent = ScreenGui
MainFrame.Size = UDim2.new(0, 300, 0, 250)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -125)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
MainFrame.BackgroundTransparency = 0.1
MainFrame.BorderSizePixel = 2
MainFrame.BorderColor3 = Color3.fromRGB(100, 150, 255)
MainFrame.Active = true
MainFrame.Draggable = true

-- Заголовок
local Title = Instance.new("TextLabel")
Title.Parent = MainFrame
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Text = "✈️ ПОЛЁТ + УДАЛЕНИЕ"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 20
Title.Font = Enum.Font.GothamBold
Title.BackgroundTransparency = 1

-- ============================================
-- 1. КНОПКА ПОЛЁТА (вкл/выкл)
-- ============================================

local FlyButton = Instance.new("TextButton")
FlyButton.Parent = MainFrame
FlyButton.Size = UDim2.new(0.8, 0, 0, 50)
FlyButton.Position = UDim2.new(0.1, 0, 0.2, 0)
FlyButton.BackgroundColor3 = Color3.fromRGB(0, 200, 100)
FlyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
FlyButton.TextSize = 18
FlyButton.Font = Enum.Font.GothamBold
FlyButton.Text = "✈️ ПОЛЁТ: ВЫКЛ"

local flying = false
local bodyVelocity = Instance.new("BodyVelocity")
bodyVelocity.MaxForce = Vector3.new(10000, 10000, 10000)

FlyButton.MouseButton1Click:Connect(function()
    flying = not flying
    
    if flying then
        Humanoid.PlatformStand = true
        bodyVelocity.Parent = HumanoidRootPart
        FlyButton.Text = "✈️ ПОЛЁТ: ВКЛ"
        FlyButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    else
        Humanoid.PlatformStand = false
        bodyVelocity.Parent = nil
        FlyButton.Text = "✈️ ПОЛЁТ: ВЫКЛ"
        FlyButton.BackgroundColor3 = Color3.fromRGB(0, 200, 100)
    end
end)

-- Управление полётом
game:GetService("RunService").Heartbeat:Connect(function()
    if not flying then return end
    
    local moveDirection = Vector3.new(0, 0, 0)
    
    if game:GetService("UserInputService"):IsKeyDown(Enum.KeyCode.W) then
        moveDirection = moveDirection + HumanoidRootPart.CFrame.LookVector
    end
    if game:GetService("UserInputService"):IsKeyDown(Enum.KeyCode.S) then
        moveDirection = moveDirection - HumanoidRootPart.CFrame.LookVector
    end
    if game:GetService("UserInputService"):IsKeyDown(Enum.KeyCode.A) then
        moveDirection = moveDirection - HumanoidRootPart.CFrame.RightVector
    end
    if game:GetService("UserInputService"):IsKeyDown(Enum.KeyCode.D) then
        moveDirection = moveDirection + HumanoidRootPart.CFrame.RightVector
    end
    if game:GetService("UserInputService"):IsKeyDown(Enum.KeyCode.Space) then
        moveDirection = moveDirection + Vector3.new(0, 1, 0)
    end
    if game:GetService("UserInputService"):IsKeyDown(Enum.KeyCode.LeftShift) then
        moveDirection = moveDirection + Vector3.new(0, -1, 0)
    end
    
    if moveDirection.Magnitude > 0 then
        bodyVelocity.Velocity = moveDirection.Unit * Settings.FlySpeed
    else
        bodyVelocity.Velocity = Vector3.new(0, 0, 0)
    end
end)

-- ============================================
-- 2. КНОПКА УДАЛЕНИЯ
-- ============================================

local DeleteButton = Instance.new("TextButton")
DeleteButton.Parent = MainFrame
DeleteButton.Size = UDim2.new(0.8, 0, 0, 50)
DeleteButton.Position = UDim2.new(0.1, 0, 0.5, 0)
DeleteButton.BackgroundColor3 = Color3.fromRGB(255, 150, 0)
DeleteButton.TextColor3 = Color3.fromRGB(255, 255, 255)
DeleteButton.TextSize = 18
DeleteButton.Font = Enum.Font.GothamBold
DeleteButton.Text = "🗑️ УДАЛИТЬ МОДЕЛИ"

DeleteButton.MouseButton1Click:Connect(function()
    local deleted = 0
    
    for _, obj in pairs(Workspace:GetDescendants()) do
        if obj:IsA("Model") then
            for _, name in pairs(Settings.ModelsToDelete) do
                if obj.Name == name then
                    obj:Destroy()
                    deleted = deleted + 1
                    break
                end
            end
        end
    end
    
    -- Показываем сколько удалили
    DeleteButton.Text = "✅ УДАЛЕНО: " .. deleted
    DeleteButton.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
    
    task.wait(1)
    DeleteButton.Text = "🗑️ УДАЛИТЬ МОДЕЛИ"
    DeleteButton.BackgroundColor3 = Color3.fromRGB(255, 150, 0)
end)

-- ============================================
-- 3. КНОПКА ОЧИСТКИ ВСЕГО (кроме игроков)
-- ============================================

local ClearAllButton = Instance.new("TextButton")
ClearAllButton.Parent = MainFrame
ClearAllButton.Size = UDim2.new(0.8, 0, 0, 50)
ClearAllButton.Position = UDim2.new(0.1, 0, 0.8, 0)
ClearAllButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
ClearAllButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ClearAllButton.TextSize = 18
ClearAllButton.Font = Enum.Font.GothamBold
ClearAllButton.Text = "🔥 УДАЛИТЬ ВСЁ (КРОМЕ ИГРОКОВ)"

ClearAllButton.MouseButton1Click:Connect(function()
    local count = 0
    
    for _, obj in pairs(Workspace:GetDescendants()) do
        -- Не удаляем игроков
        if obj:IsA("Model") and obj:FindFirstChild("Humanoid") then
            -- Пропускаем
        elseif obj:IsA("Part") or obj:IsA("Model") or obj:IsA("MeshPart") then
            -- Проверяем, что это не часть игрока
            local isPlayerPart = false
            for _, player in pairs(Players:GetPlayers()) do
                if player.Character and obj:IsDescendantOf(player.Character) then
                    isPlayerPart = true
                    break
                end
            end
            
            if not isPlayerPart then
                obj:Destroy()
                count = count + 1
            end
        end
    end
    
    ClearAllButton.Text = "✅ УДАЛЕНО: " .. count
    task.wait(1.5)
    ClearAllButton.Text = "🔥 УДАЛИТЬ ВСЁ (КРОМЕ ИГРОКОВ)"
end)

-- ============================================
-- СВЕРНУТЬ МЕНЮ (кнопка "-")
-- ============================================

local MinimizeButton = Instance.new("TextButton")
MinimizeButton.Parent = MainFrame
MinimizeButton.Size = UDim2.new(0, 30, 0, 30)
MinimizeButton.Position = UDim2.new(1, -35, 0, 5)
MinimizeButton.BackgroundColor3 = Color3.fromRGB(80, 80, 100)
MinimizeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizeButton.TextSize = 20
MinimizeButton.Font = Enum.Font.GothamBold
MinimizeButton.Text = "−"

local minimized = false
MinimizeButton.MouseButton1Click:Connect(function()
    minimized = not minimized
    
    if minimized then
        MainFrame.Size = UDim2.new(0, 300, 0, 40)
        FlyButton.Visible = false
        DeleteButton.Visible = false
        ClearAllButton.Visible = false
        MinimizeButton.Text = "+"
    else
        MainFrame.Size = UDim2.new(0, 300, 0, 250)
        FlyButton.Visible = true
        DeleteButton.Visible = true
        ClearAllButton.Visible = true
        MinimizeButton.Text = "−"
    end
end)

print("[🔥] МЕНЮ ЗАГРУЖЕНО! Нажми на кнопки на экране.")
