/**
 * Copyright [云知声] [http://www.unisound.com]
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 * @author Created by felix on 17-4-17.
 * @email   307253927@qq.com
 */
'use strict';

import {uuid, curPath, log, setDebug} from './util/util';
import MSG from './util/msg';
const rootPath = curPath("uns_oral_eval_js_sdk");
const HOST     = "https://edu.hivoice.cn";
// const HOST         = "http://192.168.6.228";
// const HOST         = "https://192.168.5.139";
const PORT         = 4443;
// const PORT         = 4986;
const modes        = ['A', 'B', 'C', 'D', 'E', 'G', 'H'];
const audioFormats = ["mp3", "opus", "amrnb"];
// const Orign        = rootPath.match(/https?:\/\/[^/?#]*/)[0];

/**
 * @param opt 配置选项
 * @param opt.appKey  appkey
 * @param opt.userId  用户Id
 * @param opt.staticPath  资源路径
 * @param [opt.addr]    评测服务器地址 default http://edu.hivoice.cn
 * @param [opt.port]    评测服务器端口号 default 8085
 * @param [opt.mode]    评测模式（包含A B C D E G H，A B D H 是常用模式） default  A
 * @param [opt.scoreCoefficient]  分数调整定制参数，可以对同样质量的语音调整得分高低，范围是0.6~1.9，默认情况下是1.0，设置越低，打分越严格，
 * @param [opt.audioFormat]  //上传的音频格式可选值 ["mp3", "opus", "amrnb"] default mp3
 * @param [opt.useSelfAudio]  如果设置为true, 将不使用内置录音(不加载录音相关组件), 调用evaluate接口进行评测
 * @param [opt.debug]  开启日志打印
 */
export default function EvalSDK(opt) {
  if (!opt.appKey || !opt.userId) {
    throw new Error("appKey & userId is required!");
  }
  let scoreCoefficient = opt.scoreCoefficient || 1.9;
  let deviceId         = void 0;
  let audioFormat      = opt.audioFormat || "mp3";
  let mode             = opt.mode || "A";
  let serverAddr       = `${opt.addr || HOST}:${opt.port || PORT}/eval/${audioFormat}`;
  let guid, recorder, cache, audio, canPlaing, isPlaing;
  
  setDebug(opt.debug);
  
  /**
   * 设置评测服务器地址
   * @param addr  评测服务器地址 如: http://edu.hivoice.cn:8085/eval/opus
   */
  this.setServerAddr = (addr) => {
    if (!addr) {
      throw new Error("addr is required");
    }
    serverAddr = addr;
  };
  
  /**
   * 上传的音频格式。 连续的opus帧，每帧有两个字节的小端头，每个opus帧由640 bytes pcm编码得到；或窄带amr
   * @param format  one of ["mp3", "opus", "amrnb"]
   */
  this.setAudioFormat = (format) => {
    if (audioFormats.indexOf(format) === -1) {
      throw new Error("可选值为:  mp3 , opus , amrnb .")
    } else {
      audioFormat = format;
    }
  };
  
  /**
   * 分数调整定制参数，
   * 可以对同样质量的语音调整得分高低，
   * 范围是0.6~1.9，默认情况下是1.0，
   * 设置越低，打分越严格，设置系数越高，
   * 打分越松，一般小学生设置系数偏高，采取鼓励模式
   * @param score
   */
  this.setScoreCoefficient = (score) => {
    if (score < 0.6 || score > 1.9) {
      throw new Error("分数调整定制参数范围是0.6~1.9")
    } else {
      scoreCoefficient = score;
    }
  };
  
  /**
   *  评测模式（包含A B C D E G H，A B D H 是常用模式）
   * @param m
   *   A：最简单模式，结果只有单词打分没有音素信息
   *   B：有音素信息，但是没有音素打分
   *   C：跟A一样，区别是最外层有Score总分
   *   D：在B的基础上，有音素打分
   *   E：返回words字段里的值，有空格和标点符号，但是没有音素打分(针对个别客户需求)
   *   G：跟D一样
   *   H：选择题打分模式
   */
  this.setModel = (m) => {
    if (modes.indexOf(m) === -1) {
      throw new Error("评测模式（包含A B C D E G H， A B D H 是常用模式）");
    } else {
      mode = m;
    }
  };
  
  /**
   * 评测
   * @param text    评测文本
   * @param voice   音频
   * @param m       评测模式
   */
  this.evaluate = (text, voice, m) => {
    if (!text) {
      return this.onError(MSG.NO_TEXT);
    } else if (!voice) {
      return this.onError(MSG.NO_VOICE);
    }
    let form = new FormData();
    form.append("text", text);
    form.append("mode", m || mode);
    form.append("voice", voice);
    fetch(serverAddr, {
      method     : "POST",
      headers    : {
        "session-id"       : guid,
        "appkey"           : opt.appKey,
        "score-coefficient": scoreCoefficient,
        "device-id"        : deviceId || "HTTP",
      },
      credentials: true,
      body       : form
    }).then(res => {
      if (res.status === 200) {
        return res.json();
      } else {
        try {
          log("service ERROR: ", res.text());
        } catch (e) {
          log(res);
        }
        this.onError(MSG.SERVER_ERROR)
      }
    }).then(data => {
      if (data) {
        this.onResult(data);
      }
    }).catch(err => {
      log(err);
      this.onError(MSG.SERVER_ERROR);
    })
  };
  
  /**
   * 开始录音
   */
  this.start = () => {
    guid      = uuid();
    canPlaing = false;
    this.onStart(guid);
    recorder.start();
  };
  
  /**
   * 停止录音并开始评测
   * @param text    评测文本
   * @param m       评测模式
   * @return {Promise}  event {text, mode, sessionId, mp3}
   */
  this.stop = (text, m) => {
    recorder.stop();
    return new Promise((resolve, reject) => {
      recorder.getBlob((mp3) => {
        cache     = mp3;
        canPlaing = true;
        this.evaluate(text, mp3, m);
        let e = {text, mode: m || mode, sessionId: guid, mp3};
        this.onStop({text, mode: m || mode, sessionId: guid, mp3});
        resolve(e);
      }, err => {
        reject(err)
      });
    })
  };
  
  /**
   * 获取本地Mp3 blob
   * @return {*}
   */
  this.getBlob = () => {
    return cache;
  };
  
  /**
   * 播放本地音频
   */
  this.playLocal = () => {
    if (!canPlaing) return;
    if (!audio) {
      audio = document.getElementById('uns-oral-eval-sdk-audio');
      if (!audio) {
        audio = document.createElement('audio');
        audio.setAttribute('id', "uns-oral-eval-sdk-audio");
        document.body.appendChild(audio);
      }
      audio.addEventListener('play', () => {
        this.onPlayLocal();
      });
      audio.addEventListener('end', () => {
        isPlaing = false;
        console.log("enen");
        this.onStopPlayLocal();
      });
      audio.addEventListener('error', () => {
        isPlaing = false;
      });
    }
    if (!isPlaing && cache) {
      audio.src = URL.createObjectURL(cache);
      setTimeout(() => {
        isPlaing = true;
        audio.play();
      }, 100)
    }
  };
  
  /**
   * 停止播放
   */
  this.stopPlayLocal = () => {
    if (audio) {
      try {
        audio.pause();
        audio.currentTime = 0;
      } catch (e) {
        log(e);
      }
      this.onStopPlayLocal();
    }
  };
  
  /**
   * jsSDK 准备好后回调函数
   */
  this.onReady = () => {
    log("onReady");
  };
  
  /**
   * 开始录音 回调
   * @param sessionId
   */
  this.onStart = (sessionId) => {
    log(sessionId);
  };
  
  /**
   * 停止录音回调
   * @param  e  //{"text":"评测文本", "mode": "评测模式", "sessionId": "sessionId"}
   */
  this.onStop = (e) => {
    log("onStop", e);
  };
  
  /**
   * 错误回调
   * @param err  //{code: 1001, msg: "error"}
   */
  this.onError = (err) => {
    log(err);
  };
  
  /**
   * 评测成功返回
   * @param url
   * @param result
   */
  this.onResult = (result) => {
    log(result);
  };
  
  /**
   * 播放本地音频回调函数
   */
  this.onPlayLocal = () => {
    log('onPlayLocal');
  };
  
  /**
   * 本地音频播放结束回调函数
   */
  this.onStopPlayLocal = () => {
    log('onStopPlayLocal');
  };
  
  if (!opt.useSelfAudio) {
    require.ensure([], () => {
      let Recorder = require(`./js/recorder.js`);
      recorder     = new Recorder({
        rootPath,
        success: this.onReady,
        error  : this.onError,
      });
    }, 'recorder');
  } else {
    this.onReady();
  }
}
