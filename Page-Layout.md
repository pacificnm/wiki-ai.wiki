# 📁 PageLayout.jsx
```javascript
import React from 'react';
import PropTypes from 'prop-types';
import {
  Box,
  Typography,
  Breadcrumbs,
  Link,
  IconButton,
  Stack
} from '@mui/material';
import MoreVertIcon from '@mui/icons-material/MoreVert';

/**
 * Layout for individual pages, showing title, breadcrumbs, and actions.
 *
 * @component
 * @param {Object} props
 * @param {string} props.title - Page title text.
 * @param {React.ReactNode} props.breadcrumbs - Breadcrumb links.
 * @param {React.ReactNode} props.actions - Action menu or buttons (optional).
 * @param {React.ReactNode} props.children - Main page content.
 * @returns {JSX.Element}
 */
export default function PageLayout({ title, breadcrumbs, actions, children }) {
  return (
    <Box sx={{ display: 'flex', flexDirection: 'column', gap: 2 }}>
      {/* Top: Breadcrumbs and Title Bar */}
      <Box>
        <Breadcrumbs aria-label="breadcrumb">
          {breadcrumbs}
        </Breadcrumbs>
        <Stack
          direction="row"
          justifyContent="space-between"
          alignItems="center"
          mt={1}
          spacing={2}
        >
          <Typography variant="h4" component="h1">
            {title}
          </Typography>
          {actions && (
            <Box>
              {actions}
            </Box>
          )}
        </Stack>
      </Box>

      {/* Main Page Content */}
      <Box>
        {children}
      </Box>
    </Box>
  );
}

PageLayout.propTypes = {
  title: PropTypes.string.isRequired,
  breadcrumbs: PropTypes.node,
  actions: PropTypes.node,
  children: PropTypes.node
};
```
# ✅ Example Usage
```javascript
import React from 'react';
import { Link, IconButton, Menu, MenuItem } from '@mui/material';
import MoreVertIcon from '@mui/icons-material/MoreVert';
import PageLayout from './PageLayout';

export default function ExamplePage() {
  const [anchorEl, setAnchorEl] = React.useState(null);
  const open = Boolean(anchorEl);

  const handleMenuClick = (event) => {
    setAnchorEl(event.currentTarget);
  };

  const handleMenuClose = () => {
    setAnchorEl(null);
  };

  return (
    <PageLayout
      title="Wiki Page Editor"
      breadcrumbs={[
        <Link underline="hover" key="1" color="inherit" href="/">Home</Link>,
        <Link underline="hover" key="2" color="inherit" href="/pages">Pages</Link>,
        <Typography key="3" color="text.primary">Edit</Typography>
      ]}
      actions={
        <>
          <IconButton onClick={handleMenuClick}>
            <MoreVertIcon />
          </IconButton>
          <Menu anchorEl={anchorEl} open={open} onClose={handleMenuClose}>
            <MenuItem onClick={handleMenuClose}>Edit</MenuItem>
            <MenuItem onClick={handleMenuClose}>Delete</MenuItem>
          </Menu>
        </>
      }
    >
      <p>This is your editable content area.</p>
    </PageLayout>
  );
}
```