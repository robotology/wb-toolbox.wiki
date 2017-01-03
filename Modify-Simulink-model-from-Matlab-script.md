These notes have been written as a reminder if in the future we will need to modify a Simulink Model (also a block) directly from Matlab code. The tricky part is in which callbacks of Simulink the code should be inserted, but at least these can provide a starting point.

## Example
Use case: an S-Function knows its size (number and size of input/output ports), but it changes at configuration time.
In this example we remove all previous input, output ports and connection, and we create them from scratch

```matlab
systemName = gcb;

% Delete all connections
allLines = find_system(systemName, 'FindAll','on',...
    'LookUnderMasks', 'on',...
    'type','line');

delete_line(allLines);

clear allLines
% Remove all input and output ports
inPorts = find_system(systemName, 'FollowLinks', 'on',...
    'LookUnderMasks', 'on',...
    'FindAll','on',...
    'BlockType', 'Inport');

if ~isempty(inPorts)
    delete_block(inPorts);
end
clear inPorts;

outPorts = find_system(systemName, 'FollowLinks', 'on',...
    'LookUnderMasks', 'on',...
    'FindAll','on',...
    'BlockType', 'Outport');

if ~isempty(outPorts)
	delete_block(outPorts);
end
clear outPorts;

% Get the S-Function block
converter = find_system(systemName, 'FollowLinks', 'on',...
    'LookUnderMasks', 'on',...
    'FindAll','on',... this is to return a vector of handles
    'BlockType', 'S-Function');

% Retrieve number of ports of converter
portinfo = get_param(converter,'PortHandles');

for i = 1 : length(portinfo.Inport)
    portName = sprintf('%s/In%d',systemName, i);
    add_block('simulink/Sources/In1', portName, 'MakeNameUnique', 'on');
    inHandle = get_param(portName,'PortHandles');
%     add_line(systemName, sprintf('In%d/1', i), sprintf('S-Function/%d',i), 'autorouting', 'on');
    %I would prefer to use handles, but for some reason I get
    %Invalid port handle
    add_line(systemName, inHandle.Outport(1), portinfo.Inport(i), 'autorouting', 'on')
end

for i = 1 : length(portinfo.Outport)
    portName = sprintf('%s/Out%d',systemName, i);
    outblock = add_block('simulink/Sinks/Out1', portName, 'MakeNameUnique', 'on');
    outHandle = get_param(portName,'PortHandles');
    add_line(systemName, portinfo.Outport(i), outHandle.Inport(1));
end

```

## Reference links 
https://it.mathworks.com/help/simulink/ug/approach-modeling-programmatically.html