import fs from 'node:fs'
import mapVar from './base/mapVar.js'

const originFilePath = 'vars.less'
const originRootPath = './'

// const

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

let numFlag = 1
// var timer = null

// // 读取文件
const readFile = (fileDir) => {
  const varsPath = `${originRootPath}/${fileDir}/${originFilePath}`
  // if (varsPath.includes('anchor')) {
  //   return
  // }
  // if (['button', 'form', 'form-item', 'dropdown', 'search'].includes(fileDir)) {
  //   console.log(fileDir)
  //   return
  // }

  fs.readFile(varsPath, 'utf8', (err, dataStr) => {
    if (err) {
      console.log(err)
    }
    // if (numFlag < 10) {
    numFlag += 1
    // console.log('读取成功', dataStr)

    const newDataStr = dataStr.replace(/var\((\S+\s?\S*)\)/g, (oldVar, baseVar1, numLine) => {
      const baseVar = baseVar1.split(',')[0]
      // console.log(oldVar, baseVar)
      let defaultValue = mapVar[baseVar]
      if (!defaultValue) {
        return oldVar
      }

      defaultValue = findTrueValue(defaultValue)
      const newVar = oldVar.replace(baseVar1, `${baseVar}, ${defaultValue}`)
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

