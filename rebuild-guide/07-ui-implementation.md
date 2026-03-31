# 第七章：终端 UI 实现

## 7.1 使用 Ink 构建声明式 UI

```typescript
// src/ui/terminal.tsx

import React, { useState, useEffect } from 'react';
import { Box, Text, useInput, useApp } from 'ink';
import { AgentLoop } from '../agent/loop.js';

interface AppProps {
  agent: AgentLoop;
}

export const App: React.FC<AppProps> = ({ agent }) => {
  const [messages, setMessages] = useState<Message[]>([]);
  const [inputValue, setInputValue] = useState('');
  const [isProcessing, setIsProcessing] = useState(false);
  const { exit } = useApp();

  useInput((input, key) => {
    if (key.return && inputValue.trim() && !isProcessing) {
      handleSubmit(inputValue);
      setInputValue('');
    } else if (key.ctrl && input === 'c') {
      exit();
    } else if (!isProcessing) {
      setInputValue(prev => prev + input);
    }
  });

  const handleSubmit = async (text: string) => {
    setIsProcessing(true);
    
    const userMsg: Message = { role: 'user', text };
    setMessages(prev => [...prev, userMsg]);

    try {
      const response = await agent.run(text);
      const assistantMsg: Message = { role: 'assistant', text: response };
      setMessages(prev => [...prev, assistantMsg]);
    } catch (error) {
      const errorMsg: Message = { 
        role: 'error', 
        text: error instanceof Error ? error.message : 'Unknown error' 
      };
      setMessages(prev => [...prev, errorMsg]);
    } finally {
      setIsProcessing(false);
    }
  };

  return (
    <Box flexDirection="column" padding={1}>
      {/* 头部 */}
      <Box marginBottom={1}>
        <Text bold color="cyan">
          ╔════════════════════════════════════════╗
        </Text>
      </Box>
      <Box marginBottom={1}>
        <Text bold color="cyan">║</Text>
        <Text bold color="white">  Claude Code Clone v0.1.0</Text>
        <Text bold color="cyan">              ║</Text>
      </Box>
      <Box marginBottom={1}>
        <Text bold color="cyan">
          ╚════════════════════════════════════════╝
        </Text>
      </Box>

      {/* 消息历史 */}
      <Box flexDirection="column" marginBottom={1}>
        {messages.map((msg, i) => (
          <MessageView key={i} message={msg} />
        ))}
        {isProcessing && (
          <Box>
            <Text color="yellow">⏳ 思考中...</Text>
          </Box>
        )}
      </Box>

      {/* 输入框 */}
      <Box>
        <Text color="green">❯ </Text>
        <Text>{inputValue}</Text>
        <Cursor />
      </Box>

      {/* 帮助提示 */}
      <Box marginTop={1}>
        <Text dimColor>
          Ctrl+C 退出 | Enter 发送
        </Text>
      </Box>
    </Box>
  );
};

interface Message {
  role: 'user' | 'assistant' | 'error';
  text: string;
}

const MessageView: React.FC<{ message: Message }> = ({ message }) => {
  const colors = {
    user: 'green',
    assistant: 'white',
    error: 'red',
  };

  const prefixes = {
    user: '👤 你',
    assistant: '🤖 AI',
    error: '❌ 错误',
  };

  return (
    <Box flexDirection="column" marginBottom={1}>
      <Text bold color={colors[message.role]}>
        {prefixes[message.role]}:
      </Text>
      <Text wrap="wrap">{message.text}</Text>
    </Box>
  );
};

const Cursor: React.FC = () => {
  const [visible, setVisible] = useState(true);

  useEffect(() => {
    const interval = setInterval(() => {
      setVisible(v => !v);
    }, 500);
    return () => clearInterval(interval);
  }, []);

  return <Text>{visible ? '▌' : ' '}</Text>;
};
```

## 7.2 进度指示器组件

```typescript
// src/ui/spinner.tsx

import React, { useEffect, useState } from 'react';
import { Text } from 'ink';

const frames = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];

interface SpinnerProps {
  label?: string;
}

export const Spinner: React.FC<SpinnerProps> = ({ label = '加载中' }) => {
  const [frame, setFrame] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setFrame(f => (f + 1) % frames.length);
    }, 80);
    return () => clearInterval(interval);
  }, []);

  return (
    <Text>
      {frames[frame]} {label}
    </Text>
  );
};
```

## 7.3 确认对话框

```typescript
// src/ui/confirm.tsx

import React from 'react';
import { Box, Text } from 'ink';
import SelectInput from 'ink-select-input';

interface ConfirmProps {
  message: string;
  onSelect: (confirmed: boolean) => void;
}

export const Confirm: React.FC<ConfirmProps> = ({ message, onSelect }) => {
  const items = [
    { label: '✅ 确认执行', value: true },
    { label: '❌ 取消', value: false },
  ];

  return (
    <Box flexDirection="column">
      <Text bold color="yellow">⚠️  权限确认</Text>
      <Text>{message}</Text>
      <Box marginTop={1}>
        <SelectInput
          items={items}
          onSelect={item => onSelect(item.value as boolean)}
        />
      </Box>
    </Box>
  );
};
```

## 7.4 代码高亮显示

```typescript
// src/ui/syntax-highlight.tsx

import React from 'react';
import { Text } from 'ink';

// 简化的语法高亮（生产环境使用 highlight.js 或 prism）
export const CodeBlock: React.FC<{ code: string; language?: string }> = ({ 
  code, 
  language = 'text' 
}) => {
  const lines = code.split('\n');

  return (
    <Box flexDirection="column">
      {lines.map((line, i) => (
        <Text key={i} color="gray">
          {String(i + 1).padStart(3, ' ')} │ {line}
        </Text>
      ))}
    </Box>
  );
};
```
