-- Tải thư viện Rayfield UI chính thức
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- ==================== CẤU HÌNH CỬA SỔ CHÍNH ====================
local Window = Rayfield:CreateWindow({
   Name = "NDK Hub",
   LoadingTitle = "NDK Hub Loading...",
   LoadingSubtitle = "by NDK",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "NDKHubConfig",
      FileName = "MainConfig"
   },
   Discord = {
      Enabled = false,
      Invite = "",
      RememberJoins = true
   },
   KeySystem = false -- Tắt hệ thống Key cho tiện sử dụng
})

-- ==================== TẠO CÁC TAB ====================
local MainTab = Window:CreateTab("Tính Năng", "home") -- Tab tính năng người chơi
local ScriptsTab = Window:CreateTab("Danh Sách Script", "code") -- Tab chứa các script của bạn

-- ==================== TAB CHÍNH ====================
local Player = game:GetService("Players").LocalPlayer

MainTab:CreateSlider({
   Name = "Tốc độ chạy",
   Info = "Thay đổi tốc độ di chuyển nhân vật",
   Range = {16, 500},
   Increment = 1,
   Suffix = "Speed",
   CurrentValue = 16,
   Flag = "WalkSpeedSlider",
   Callback = function(Value)
      pcall(function() Player.Character.Humanoid.WalkSpeed = Value end)
   end,
})

MainTab:CreateSlider({
   Name = "Độ cao nhảy",
   Info = "Thay đổi lực nhảy nhân vật",
   Range = {50, 1000},
   Increment = 1,
   Suffix = "Power",
   CurrentValue = 50,
   Flag = "JumpPowerSlider",
   Callback = function(Value)
      pcall(function() Player.Character.Humanoid.JumpPower = Value end)
   end,
})

-- ==================== TAB DANH SÁCH SCRIPT ====================

ScriptsTab:CreateButton({
   Name = "Gist AFK Script",
   Callback = function()
      loadstring(game:HttpGet("https://gist.githubusercontent.com/hubedubdei-afk/1dc1fd27f4f1db90238cae54eff264dd/raw/9c8f103428355eccf1c70ec8c99911515920f877/gistfile1.txt"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Dragon Hub (Pirates)",
   Callback = function()
      getgenv().team = "Pirates"
      loadstring(game:HttpGet("https://raw.githubusercontent.com/dragonhubdev/dragonwitheveryone/refs/heads/main/Main-BF.lua"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Trau Hub V10",
   Callback = function()
      loadstring(game:HttpGet("https://raw.githubusercontent.com/trungdao2k4/buffalo/refs/heads/main/trauhubv10"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "HoHo Hub",
   Callback = function()
      loadstring(game:HttpGet("https://raw.githubusercontent.com/acsu123/HOHO_H/main/Loading_UI"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Redz Hub (Marines)",
   Callback = function()
      getgenv().team = "Marines"
      loadstring(game:HttpGet("https://raw.githubusercontent.com/fakekuri/idk-hub/refs/heads/main/RedzHub.luau"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Fix Lag",
   Callback = function()
      loadstring(game:HttpGet("https://raw.githubusercontent.com/TurboLite/Script/main/FixLag.lua"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Hop Server",
   Callback = function()
      loadstring(game:HttpGet("https://raw.githubusercontent.com/fakekuri/Okhubhere/refs/heads/main/Hopserver.lua"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Luarmor Loader",
   Callback = function()
      loadstring(game:HttpGet("https://api.luarmor.net/files/v4/loaders/e86ed284a22672d29e906214e7bbf8b9.lua"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "CY Lua Script",
   Callback = function()
      loadstring(game:HttpGet("https://raw.githubusercontent.com/mizuharasup/free/refs/heads/main/cy.lua"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Quantum Onyx",
   Callback = function()
      loadstring(game:HttpGet("https://raw.githubusercontent.com/flazhy/QuantumOnyx/refs/heads/main/QuantumOnyx.lua"))()
   end,
})

ScriptsTab:CreateButton({
   Name = "Banana Hub",
   Callback = function()
      loadstring(game:HttpGet("https://raw.githubusercontent.com/longhihilonghihi-hub/BananaHub/refs/heads/main/CombackVersion"))()
   end,
})

-- Thông báo khi menu đã nạp thành công
Rayfield:Notify({
   Title = "Thành Công!",
   Content = "NDK Hub đã sẵn sàng sử dụng.",
   Duration = 5,
   Image = "check",
})
