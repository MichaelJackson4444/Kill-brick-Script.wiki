local Partname = script.Parent

Partname.Touched:Connect(function(otherpart)
	local humanoid = otherpart.Parent:FindFirstChild("Humanoid")
	
	if humanoid then
		humanoid.Health = 0
	end
end)
Note- Fill in Partname with the parts name