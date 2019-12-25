一、首先介绍Math.sin和Math.cos方法，即数学里面正弦，余弦取值：
Math.sin和Math.cos方法传值不是我们常说的角度，而是弧度，弧度计算公式为：角度 * 2Math.PI/360，即：角度 * Math.PI/180，如30度角的正弦值为：Math.sin(30 * Math.PI / 180)。

二、如何获取圆上某点的坐标：
假设圆点坐标(a, b)，半径为r，角度为α，则圆上某点坐标(x, y)中，x = a + r * Math.cos(α * Math.PI / 180)，y = b + r * Math.sin(α * Math.PI / 180)。