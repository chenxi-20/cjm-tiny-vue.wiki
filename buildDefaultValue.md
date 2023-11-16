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

// 读取文件
const readFile = (fileDir) => {
  const varsPath = `${originRootPath}/${fileDir}/${originFilePath}`
  fs.readFile(varsPath, 'utf8', (err, dataStr) => {
    if (err) {
      console.log(err)
    }
    if (numFlag < 15) {
      numFlag += 1

      const newDataStr = dataStr.replace(/var\((\S+)\)/g, (oldVar, offset, numLine) => {
        let defaultValue = mapVar[offset]
        if (!defaultValue) {
          return oldVar
        }

        if (defaultValue.includes('var(')) {
          const subVar = defaultValue.replace('var(', '').replace(')', '')
          defaultValue = mapVar[subVar]
        }
        const newVar = oldVar.replace(offset, `${offset}, ${defaultValue}`)
        return newVar
      })
      // console.log('新字符', newDataStr)
      writeFile(varsPath, newDataStr)
    }
  })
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
