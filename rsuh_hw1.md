# Домашняя работа 1 
`Выберите одну из картинок ниже и постарайтесь визуализировать ее в Pajek максимально приближенно к реальности. Используйте разные возможности для визуализации узлов и связей (форма, цвет) и подписей (лейблов узлов). Сделайте картинку и опишите логику ее воссоздания.`

1. 
![image](https://github.com/user-attachments/assets/2ac910ac-2c77-402f-94d3-d2a9bbe1e4f7)

2. 
![image](https://github.com/user-attachments/assets/245d8fb7-fc92-4e1a-8876-718b9bc70648)

3. 
![image](https://github.com/user-attachments/assets/e93c98f7-deac-442f-8ef5-e7ca5dc90349)

(или найдите свою картинку с небольшой по размеру сетью)

## Пример выполнения задания 

Create the network similar to the following one:     

![image](https://github.com/Daria-Maltseva/pajek/assets/40298662/68c0529b-c308-4ce2-ad64-17068e2ecf1b)

### How to make it 
```
*Vertices 7 
1 "Joel" 
2 "Sue"
3 "Diane"
4 "Mark"
5 "Bob"
6 "Cynthia"
7 "Lynn"
*Arcs :1 "Rejection"
3 6 
6 2
5 2 
*Arcs :2 "Attraction"
3 1
6 1 
7 1 
7 4 
5 3 
*Edges :3 "Mutual Rejection"
3 2 
*Edges :4 "Mutual Attraction"
1 2 
4 2 
4 3 
```
To differentiate the types of arcs and edges: 
```
Draw Network 
Options - Colors - Arcs / Edges - Relation number 
```
It will result with something similar: 
![HW1](https://github.com/Daria-Maltseva/pajek/assets/40298662/c3332402-8e21-4f53-8100-569bfe22e8ab)

To differentiate the types of nodes, add partition:  
```
*Vertices 7 
1
2
2
1 
1 
2 
2 
```
And draw: 
```
Draw Network + First Partition 
```
![HW1_col](https://github.com/Daria-Maltseva/pajek/assets/40298662/560b69d1-b350-475a-8b39-2233850faf02)

Save network with coordinates: 
```
*Vertices 7
 1 "Joel"                                   0.5087    0.4023    0.5000
 2 "Sue"                                    0.6371    0.1447    0.5000
 3 "Diane"                                  0.3352    0.2041    0.5000
 4 "Mark"                                   0.4723    0.7033    0.5000
 5 "Bob"                                    0.6371    0.7308    0.5000
 6 "Cynthia"                                0.3352    0.5485    0.5000
 7 "Lynn"                                   0.6918    0.4023    0.5000
*Arcs :1 "Rejection"
 3  6 1
 6  2 1
 5  2 1
*Arcs :2 "Attraction"
 3  1 1
 6  1 1
 7  1 1
 7  4 1
 5  3 1
*Edges :3 "Mutual Rejection"
 2  3 1
*Edges :4 "Mutual Attraction"
 1  2 1
 2  4 1
 3  4 1
```
But with some more manipulations, you can get something very similar to the first one: 
![HWfin](https://github.com/Daria-Maltseva/pajek/assets/40298662/5f11fff2-354b-4917-b315-bc3e96e0c58d)

![image](https://github.com/Daria-Maltseva/pajek/assets/40298662/68c0529b-c308-4ce2-ad64-17068e2ecf1b) 

Learn how to do it in [Seminar 2. Advanced visualization](https://github.com/Daria-Maltseva/pajek/wiki/Visual)    