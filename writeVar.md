import fs from 'node:fs'
import { mapVar } from './base/mapVar.js'

const originFilePath = 'vars.less'
const originRootPath = './'

// // 1、将mapVar.js里面的非tv-base变量的键值改为常量，以便组件的vars.less做匹配
// const newMapVar = {}
// for (let k in mapVar) {
//   if (mapVar[k].includes('var(')) {
//     const start = mapVar[k].indexOf('--tv')
//     // const value = mapVar[k].replace('var(').replace(')').trim()
//     const value = mapVar[k].slice(start, -1)
//     // console.log(k, value)
//     newMapVar[k] = mapVar[value]
//   } else if (!k.includes('--tv-base')) {
//     newMapVar[k] = mapVar[k]
//   }
// }
// console.log(newMapVar)

// 读取目录
fs.readdir(originRootPath, (err, data) => {
  if (err) {
    console.log(err)
    return
  }
  data.forEach((fileDir) => {
    // 判断是文件还是目录
    // console.log(fileDir)
    mkStat(fileDir)
  })
})

// 判断是文件还是目录
const mkStat = (fileDir) => {
  const statPath = `${originRootPath}/${fileDir}`
  fs.stat(statPath, (err, data) => {
    if (err) {
      console.log(err)
      return
    }
    // 如果是目录
    // 则判断是否存在某文件
    if (data.isDirectory()) {
      isFileExist(fileDir)
    } else {
      // console.log(fileDir, '是文件，不是目录，跳过')
    }
  })
}

// 判断某目录下某文件是否存在
const isFileExist = (fileDir) => {
  const path = `${originRootPath}/${fileDir}/${originFilePath}`
  fs.exists(path, (exist) => {
    if (exist) {
      // console.log(path, '文件存在，读取信息')
      readFile(fileDir)
    }
  })
}

const countSimilarElements = (a1, a2) => {
  return a1.filter((item) => a2.includes(item)).length
}

// // 读取文件
const readFile = (fileDir) => {
  const varsPath = `${originRootPath}/${fileDir}/${originFilePath}`
  if (!varsPath.includes('steps')) {
    return
  }

  fs.readFile(varsPath, 'utf8', (err, dataStr) => {
    if (err) {
      console.log(err)
    }

    const newDataStr = dataStr.replace(/var\((\S+\s?\S*)\)/g, (oldVar, baseVar1, numLine) => {
      const baseVar = baseVar1.split(',')[0]
      let varValue = baseVar1.split(',')[1]
      // console.log(oldVar, baseVar, '---varValue', varValue)
      if (!varValue) {
        return oldVar
      }

      varValue = varValue.trim()

      let newBaseVar = baseVar
      let similarNumber = 0
      for (let k in mapVar) {
        const arrK = k.slice(5).split('-')
        const arrBaseVar = baseVar.slice(5).split('-')
        if (mapVar[k] === varValue) {
          const currentSimilarNumber = countSimilarElements(arrK, arrBaseVar)
          if (similarNumber < currentSimilarNumber) {
            // console.log(k, baseVar)
            newBaseVar = k
            similarNumber = currentSimilarNumber
          } else if (similarNumber === currentSimilarNumber && Math.abs(k.length - baseVar.length) < 3) {
            // 不能超过3个字符
            // console.log(k, baseVar)
            newBaseVar = k
          }
          // break
        }
      }

      const newVar = oldVar.replace(baseVar1, `${newBaseVar}, ${varValue}`)
      // console.log(newVar)
      return newVar
    })
    // console.log('新字符', newDataStr)
    writeFile(varsPath, newDataStr)
  })
}

const findTrueValue = (defaultValue) => {
  if (defaultValue.includes('var(')) {
    let subVar = defaultValue.replace(/var\((\S+)\)/g, (subOldVar, subBaseVar) => {
      let subDefaultValue = mapVar[subBaseVar]
      if (!subDefaultValue) {
        return subOldVar
      }

      return findTrueValue(subDefaultValue)
    })

    if (subVar.includes('calc(')) {
      subVar = subVar.replace('calc(', '').replace(')', '').replace('px', '')
      subVar = eval(subVar) + 'px'
    }

    return subVar
  }
  return defaultValue
}

// 写入文件
function writeFile(filePath, data) {
  fs.writeFile(filePath, data, 'utf8', (err) => {
    if (err) {
      console.log('写入文件失败')
    }
    console.log('写入成功')
  })
}
