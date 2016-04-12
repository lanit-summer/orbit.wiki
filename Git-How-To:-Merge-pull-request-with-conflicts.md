# Разрешение конфликтов в Pull Request

## Когда случаются
 Обычно каждый pull request может быть замержен автоматически, при условии что перед коммитом была взята последняя версия соответствующей ветки репозитория. Но если какие-то изменения были внесены в репозиторий после создания pull request'a - в этом случае при мерже могут возникнуть конфликты.

## Как выглядит pull request с конфликтами
 Если pull request не может быть замержен автоматически, то внизу будет написано:
  This branch as conflicts that must be resolved
 и вам будет предложено замержить изменения вручную.

## Как замержить pull request вручную
Для этого нужно:
 * Взять последнюю версию ветки, куда нужно мержить(далее master) в свой форк или ветку локально 
 * Открыть там командную строку git(или любое другое средство для работы с git, которое вы используете)
 * В pull request'e с конфликтами нажать на   
![](https://help.github.com/assets/images/help/pull_requests/pull_request_show_command_line_merge.png)
   Здесь будет предложена инструкция для дальнейших действий.  
 * Сделать checkout новой ветки специально для того, чтобы потом в эту ветку взять конфликтные изменения из pull request'a.  
 Это делается с помощью команды: **git checkout -b elizakuz-master master** (будет создана новая ветка elizakuz-master и git переключится на нее вместо текущей ветки master)
 Результатом выполнения будет: **Switched to a new branch 'elizakuz-master'**

 * Берем в эту новую ветку текущие изменения из pull requesta. Под изменениями в pull request понимаются изменения, сделанные в форке или ветке, откуда этот pull request был создан. 
  Изменения берутся с помощью команды: **git pull https://github.com/elizakuz/orbit.git master**

 * Далее, если мы захотим замержить наши конфликтные изменения в ветку master, то git предупредит, что это невозможно:
   **git merge --no-ff elizakuz-master**
   **fatal: Exiting because of an unresolved conflict.**

 * Для того, чтобы замержить изменения, нам нужно пойти непосредственно в код программы,в место вызывающее конфликты. Там конфликт будет выглядить следующим образом:  

`   <<<<<<< HEAD     
``// fuel mass flow rate * specific impulse of the engine`  `     
``vec calculateTractiveForce(double massLevel, double specificImpulse, vec speed) `  `     
``=======`    
`// Calculate tractive force using next formula: `
`//                  mLevel * impulse * (vectorOrientation / scalarOrientation)`
`// Input parameters:`
`// massLevel - fuel mass flow`
`// impulse - specific impulse`
`// (vectorOrientation / scalarOrientation) - unit vector of ship orientation`
`vec calculateTractiveForce(double massLevel, double impulse, vec vectorOrientation) `
`>>>>>>> 13fb828a839e40743b7e48d0c2bd4391891a4849`
``{`

 * Для разрешения конфликта  нужно выбрать корректную версию и привести код в следующее состояние:  

   `// Calculate tractive force using next formula:     
//                  mLevel * impulse * (vectorOrientation / scalarOrientation)      
// Input parameters:           
// massLevel - fuel mass flow            
// impulse - specific impulse            
// (vectorOrientation / scalarOrientation) - unit vector of ship orientation         
vec calculateTractiveForce(double massLevel, double impulse, vec vectorOrientation)          
{`
   
 * После приведения кода в нужное состояние, нужно закоммитить изменения:
   **git add "Orbit (VS)/OrbitSimulator/ORbitSimulator.cpp"**
   **git commit -m "Message for commit"**
 * Далее, нужно из форка или ветки где вы работали и мержили изменения(master ветка) сделать pull request в репозиторий, куда был сделан pull request с конфликтами. В этот раз все будет смержено автоматически.  

 