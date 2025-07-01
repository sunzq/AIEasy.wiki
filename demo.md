

package main

import "fmt"

// 1. 定义接口

type Beverage interface {

    Brew()

    AddCondiments()

}

// 2. 模板结构体

type BeverageTemplate struct {

    beverage Beverage

}

// 3. 固定步骤方法

func (b *BeverageTemplate) boilWater() {

    fmt.Println("煮沸水")

}

func (b *BeverageTemplate) pourInCup() {

    fmt.Println("倒入杯子")

}

// 4. 模板方法（算法骨架）

func (b *BeverageTemplate) Prepare() {

    b.boilWater()

    b.beverage.Brew()

    b.pourInCup()

    b.beverage.AddCondiments()

}

// 具体实现：咖啡

type Coffee struct{}

func (c *Coffee) Brew() {

    fmt.Println("用滤网冲泡咖啡")

}

func (c *Coffee) AddCondiments() {

    fmt.Println("加糖和牛奶")

}

// 具体实现：茶

type Tea struct{}

func (t *Tea) Brew() {

    fmt.Println("用热水浸泡茶叶")

}

func (t *Tea) AddCondiments() {

    fmt.Println("加柠檬")

}

func main() {

    coffee := &BeverageTemplate{beverage: &Coffee{}}

    coffee.Prepare() // 制作咖啡

    tea := &BeverageTemplate{beverage: &Tea{}}

    tea.Prepare() // 制作茶

}