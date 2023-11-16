const fs = require('fs')
const mapVar = require('./base/mapVar')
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
      return
    }
  })
}

let numFlag = 1
// var timer = null

// // 读取文件
const readFile = (fileDir) => {
  const varsPath = `${originRootPath}/${fileDir}/${originFilePath}`
  fs.readFile(varsPath, 'utf8', (err, dataStr) => {
    if (err) {
      console.log(err)
    }
    // if (numFlag < 10) {
    numFlag += 1
    // console.log('读取成功', dataStr)

    const newDataStr = dataStr.replace(/var\((\S+)\)/g, (oldVar, baseVar, numLine) => {
      let defaultValue = mapVar[baseVar]
      if (!defaultValue) {
        return oldVar
      }

      defaultValue = findTrueValue(defaultValue)
      // console.log(oldVar, baseVar, defaultValue)
      const newVar = oldVar.replace(baseVar, `${baseVar}, ${defaultValue}`)
      // console.log(newVar)
      return newVar
    })
    // console.log('新字符', newDataStr)
    // if (timer) {
    //   clearTimeout(timer)
    //   timer = null
    // }
    // // 计时器：用来判断是否已经读取完成
    // timer = setTimeout(() => {
    writeFile(varsPath, newDataStr)
    // }, 1000)
    // }
  })
}

const findTrueValue = (defaultValue) => {
  if (defaultValue.includes('var(')) {
    let subVar = defaultValue.replace(/var\((\S+)\)/g, (subOldVar, subBaseVar) => {
      let subDefaultValue = mapVar[subBaseVar]
      if (!subDefaultValue) {
        return subOldVar
      }

      // if (defaultValue.includes('calc(')) {
      // console.log(subOldVar, subDefaultValue)
      // return subOldVar.replace(subOldVar, subDefaultValue)
      return findTrueValue(subDefaultValue)
      // return subDefaultValue
      // } else {
      //   return subOldVar.replace(subBaseVar, `${subBaseVar}, ${subDefaultValue}`)
      // }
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
